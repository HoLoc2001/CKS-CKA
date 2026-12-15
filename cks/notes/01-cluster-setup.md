# CKS 01 – Cluster Setup

**Domain:** Cluster Setup (15%) · **Lộ trình:** [Tuần 1](../lo-trinh-cks.md)

Mục tiêu sau bài này:
- Dùng NetworkPolicy để khóa truy cập ở mức cluster, chặn metadata endpoint.
- Chạy kube-bench (CIS Benchmark), đọc báo cáo và sửa cấu hình apiserver, kubelet, etcd.
- Cấu hình Ingress với TLS.
- Bảo vệ node metadata và các endpoint của thành phần.
- Xác minh binary Kubernetes trước khi dùng.

---

## 1. NetworkPolicy cho bảo mật

Ôn lại cơ bản ở [CKA 04](../../cka/notes/04-services-networking.md#3-networkpolicy). Ở CKS, trọng tâm là **mặc định chặn hết** rồi mở có chọn lọc.

### Default deny cả hai chiều

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny
  namespace: prod
spec:
  podSelector: {}
  policyTypes: ["Ingress", "Egress"]
```

### Chặn truy cập cloud metadata

Trên cloud, `169.254.169.254` trả về credential của node (IAM role). Pod bị chiếm quyền có thể đọc được. Chặn bằng egress `ipBlock.except`:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: deny-metadata
  namespace: prod
spec:
  podSelector: {}
  policyTypes: ["Egress"]
  egress:
  - to:
    - ipBlock:
        cidr: 0.0.0.0/0
        except:
        - 169.254.169.254/32
```

Muốn chỉ một nhóm pod được truy cập metadata, tạo thêm policy allow riêng cho nhóm đó (policy cộng dồn):

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-metadata-for-agent
  namespace: prod
spec:
  podSelector:
    matchLabels: { role: metadata-accessor }
  policyTypes: ["Egress"]
  egress:
  - to:
    - ipBlock: { cidr: 169.254.169.254/32 }
```

Một số CNI có policy toàn cluster (Calico `GlobalNetworkPolicy`, Cilium `CiliumClusterwideNetworkPolicy`) để không phải lặp lại cho từng namespace.

## 2. CIS Benchmark với kube-bench

CIS Kubernetes Benchmark là bộ khuyến nghị cấu hình an toàn. **kube-bench** (Aqua Security) tự kiểm tra node theo benchmark.

```bash
# Chạy trực tiếp trên node (máy thi thường đã cài sẵn)
kube-bench run --targets master          # control plane: apiserver, scheduler, controller-manager, etcd
kube-bench run --targets node            # kubelet
kube-bench run --targets etcd
kube-bench run --targets master --check 1.2.16    # chỉ một mục
kube-bench run --targets master | grep -A3 FAIL

# Hoặc chạy dưới dạng Job
kubectl apply -f https://raw.githubusercontent.com/aquasecurity/kube-bench/main/job.yaml
kubectl logs job/kube-bench
```

Mỗi mục `[FAIL]` có phần **Remediation** nói rõ sửa file nào, flag gì. Các mục hay gặp:

| Thành phần | File | Sửa |
|---|---|---|
| apiserver | `/etc/kubernetes/manifests/kube-apiserver.yaml` | `--profiling=false`, `--authorization-mode=Node,RBAC` (không có `AlwaysAllow`), `--anonymous-auth=false`, `--enable-admission-plugins=NodeRestriction`, `--audit-log-path`, `--audit-log-maxage=30`… |
| controller-manager | `kube-controller-manager.yaml` | `--profiling=false`, `--terminated-pod-gc-threshold=10`, `--use-service-account-credentials=true` |
| scheduler | `kube-scheduler.yaml` | `--profiling=false`, `--bind-address=127.0.0.1` |
| etcd | `etcd.yaml` | `--client-cert-auth=true`, `--auto-tls=false`, `--peer-client-cert-auth=true` |
| kubelet | `/var/lib/kubelet/config.yaml` | `authentication.anonymous.enabled: false`, `authorization.mode: Webhook`, `readOnlyPort: 0`, `protectKernelDefaults: true` |
| Quyền file | `/etc/kubernetes/pki/*.key`, `/var/lib/etcd` | `chmod 600`, `chown etcd:etcd` |

Quy trình sửa an toàn:

```bash
cp /etc/kubernetes/manifests/kube-apiserver.yaml /root/kube-apiserver.yaml.bak   # backup NGOÀI thư mục manifests
vim /etc/kubernetes/manifests/kube-apiserver.yaml
watch crictl ps                                   # đợi apiserver chạy lại
kube-bench run --targets master --check 1.2.x     # chạy lại để xác nhận PASS
```

Sửa kubelet:

```bash
vim /var/lib/kubelet/config.yaml
systemctl daemon-reload && systemctl restart kubelet
systemctl status kubelet
```

## 3. Ingress với TLS

```bash
# Tạo cert tự ký cho lab
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout tls.key -out tls.crt -subj "/CN=secure.example.com" \
  -addext "subjectAltName=DNS:secure.example.com"
kubectl create secret tls secure-tls --cert=tls.crt --key=tls.key -n web
```

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: secure
  namespace: web
  annotations:
    nginx.ingress.kubernetes.io/ssl-redirect: "true"    # riêng controller nginx: ép HTTP → HTTPS
spec:
  ingressClassName: nginx
  tls:
  - hosts: ["secure.example.com"]
    secretName: secure-tls        # Secret phải cùng namespace với Ingress
  rules:
  - host: secure.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: web
            port: { number: 80 }
```

```bash
curl -kv https://secure.example.com:<https-nodeport>/ --resolve secure.example.com:<https-nodeport>:<node-ip>
# Kiểm tra cert được phục vụ có đúng CN không
```

Với Gateway API, TLS khai báo ở listener của Gateway (`tls.mode: Terminate`, `certificateRefs`), xem [CKA 04](../../cka/notes/04-services-networking.md#5-gateway-api).

## 4. Bảo vệ node metadata và endpoint

Các cổng cần biết:

| Cổng | Thành phần | Ghi chú |
|---|---|---|
| 6443 | kube-apiserver | Cổng duy nhất nên mở ra ngoài control plane |
| 2379–2380 | etcd client/peer | Chỉ control plane truy cập |
| 10250 | kubelet API | Cho phép exec/logs vào pod, **phải** tắt anonymous |
| 10255 | kubelet read-only | Không xác thực, tắt bằng `readOnlyPort: 0` |
| 10257 / 10259 | controller-manager / scheduler | Bind `127.0.0.1` |
| 30000–32767 | NodePort | |

Cấu hình kubelet an toàn:

```yaml
# /var/lib/kubelet/config.yaml (trích)
authentication:
  anonymous:
    enabled: false
  webhook:
    enabled: true
  x509:
    clientCAFile: /etc/kubernetes/pki/ca.crt
authorization:
  mode: Webhook            # không phải AlwaysAllow
readOnlyPort: 0
```

Kiểm tra:

```bash
curl -sk https://<node-ip>:10250/pods                 # phải trả 401 Unauthorized
ss -tlnp | grep -E '10250|10255|2379'
```

Bảo vệ metadata của node:
- NetworkPolicy chặn `169.254.169.254` (mục 1).
- Admission plugin **NodeRestriction**: kubelet chỉ được sửa object Node và Pod của chính nó, không tự gắn label `node-restriction.kubernetes.io/*`.
- Trên cloud: dùng IMDSv2 (AWS) / GKE Workload Identity để pod không đọc được credential node.

## 5. Xác minh binary

Trước khi cài kubectl/kubelet/kubeadm, so checksum với file chính thức trên `dl.k8s.io`:

```bash
VER=v1.37.0
curl -LO https://dl.k8s.io/$VER/bin/linux/amd64/kubectl
curl -LO https://dl.k8s.io/$VER/bin/linux/amd64/kubectl.sha256
echo "$(cat kubectl.sha256)  kubectl" | sha256sum --check        # kubectl: OK

# Có cả file .sha512
curl -LO https://dl.k8s.io/$VER/bin/linux/amd64/kubelet.sha512
echo "$(cat kubelet.sha512)  kubelet" | sha512sum --check

# Đề hay cho hash sẵn: so sánh trực tiếp
sha512sum /usr/bin/kubelet
```

Dạng câu hỏi thường gặp: cho vài binary (hoặc file tar `kubernetes-server-linux-amd64.tar.gz`) và các hash, yêu cầu xóa những binary **không khớp**. Hash của bản phát hành cũng được đăng trong CHANGELOG trên GitHub.

So sánh binary đang chạy trong container với bản chính thức:

```bash
crictl ps | grep apiserver
crictl inspect <id> | grep -i pid
sha512sum /proc/<pid>/root/usr/local/bin/kube-apiserver
```

---

## Bài tập thực hành

1. Namespace `payment`: default deny ingress + egress, cho phép DNS, chặn metadata `169.254.169.254` cho mọi pod.
2. Chạy kube-bench cho control plane, sửa 3 mục FAIL bất kỳ của apiserver và 2 mục của kubelet. Chạy lại để thấy PASS.
3. Tắt profiling của kube-scheduler và kube-controller-manager.
4. Tạo Ingress HTTPS cho host `bank.local`, ép redirect HTTP sang HTTPS. Kiểm tra bằng `curl`.
5. Kiểm tra kubelet trên worker có cho anonymous truy cập không. Nếu có, tắt đi.
6. Tải kubectl và kubelet đúng phiên bản cluster, xác minh checksum. Tạo một file giả mạo và chứng minh checksum không khớp.

<details>
<summary>Gợi ý đáp án</summary>

1. Ba policy: default-deny; allow egress DNS (UDP/TCP 53 tới kube-dns); egress `0.0.0.0/0 except 169.254.169.254/32`.
2. Mục 2, nhớ backup manifest.
3. Thêm `- --profiling=false` vào `command` của hai manifest.
4. Mục 3.
5. `curl -sk https://<node>:10250/pods`; nếu trả JSON thì sửa `authentication.anonymous.enabled: false`, `authorization.mode: Webhook`, restart kubelet.
6. Mục 5.

</details>

## Tài liệu chính thức

- [Network Policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/)
- [kube-bench](https://github.com/aquasecurity/kube-bench), [CIS Kubernetes Benchmark](https://www.cisecurity.org/benchmark/kubernetes)
- [Ingress TLS](https://kubernetes.io/docs/concepts/services-networking/ingress/#tls)
- [Kubelet authentication/authorization](https://kubernetes.io/docs/reference/access-authn-authz/kubelet-authn-authz/)
- [Ports and Protocols](https://kubernetes.io/docs/reference/networking/ports-and-protocols/)
- [Install kubectl – validate binary](https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/)
