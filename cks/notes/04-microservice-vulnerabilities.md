# CKS 04 – Minimize Microservice Vulnerabilities

**Domain:** Minimize Microservice Vulnerabilities (20%) · **Lộ trình:** [Tuần 4](../lo-trinh-cks.md)

Mục tiêu sau bài này:
- Áp dụng Pod Security Standards bằng Pod Security Admission và viết securityContext đạt mức `restricted`.
- Quản lý Secret an toàn, bật mã hóa Secret trong etcd.
- Cô lập workload: multi-tenancy, sandbox container (gVisor, Kata) bằng RuntimeClass.
- Mã hóa traffic pod-to-pod với Cilium hoặc Istio.

---

## 1. Pod Security Standards và Pod Security Admission

**Pod Security Standards** định nghĩa 3 mức:

| Mức | Ý nghĩa |
|---|---|
| `privileged` | Không giới hạn |
| `baseline` | Chặn leo thang đã biết: privileged, hostNetwork/hostPID/hostIPC, hostPath, hostPort, thêm capability nguy hiểm |
| `restricted` | Baseline + bắt buộc: `runAsNonRoot`, `allowPrivilegeEscalation: false`, `capabilities.drop: ["ALL"]`, seccomp `RuntimeDefault`/`Localhost`, chỉ một số loại volume |

**Pod Security Admission** (admission plugin `PodSecurity`, bật sẵn) áp dụng mức qua **label namespace**, với 3 mode:

| Mode | Vi phạm thì |
|---|---|
| `enforce` | Từ chối pod |
| `audit` | Ghi vào audit log |
| `warn` | Hiện cảnh báo cho người dùng |

```bash
kubectl label ns prod \
  pod-security.kubernetes.io/enforce=restricted \
  pod-security.kubernetes.io/enforce-version=latest \
  pod-security.kubernetes.io/warn=restricted \
  pod-security.kubernetes.io/audit=restricted

# Thử xem pod hiện có có vi phạm không (dry-run, không đổi gì)
kubectl label --dry-run=server --overwrite ns prod pod-security.kubernetes.io/enforce=restricted
```

Lưu ý quan trọng: `enforce` chỉ chặn **pod mới**. Deployment đã chạy thì không bị ảnh hưởng, nhưng khi ReplicaSet tạo lại pod sẽ bị từ chối; lỗi nằm ở **ReplicaSet**, không phải ở Deployment:

```bash
kubectl get events -n prod | grep -i forbidden
kubectl describe rs -n prod | grep -A3 Warning
```

### Pod đạt mức restricted

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: restricted-ok
  namespace: prod
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 1000
    runAsGroup: 3000
    fsGroup: 2000
    seccompProfile:
      type: RuntimeDefault
  containers:
  - name: app
    image: nginxinc/nginx-unprivileged:1.27     # image chạy không cần root, lắng nghe 8080
    ports:
    - containerPort: 8080
    securityContext:
      allowPrivilegeEscalation: false
      readOnlyRootFilesystem: true
      capabilities:
        drop: ["ALL"]
    volumeMounts:
    - { name: tmp, mountPath: /tmp }             # chỗ cần ghi thì dùng emptyDir
  volumes:
  - name: tmp
    emptyDir: {}
```

Các trường `securityContext` quan trọng:

| Trường | Mức | Tác dụng |
|---|---|---|
| `runAsUser`, `runAsGroup` | pod/container | UID/GID chạy process |
| `runAsNonRoot: true` | pod/container | Từ chối chạy nếu UID là 0 |
| `fsGroup` | pod | GID sở hữu volume |
| `privileged: true` | container | **Tránh**: gần như root trên host |
| `allowPrivilegeEscalation: false` | container | Chặn setuid/`no_new_privs` |
| `capabilities.drop/add` | container | Bỏ hết rồi thêm đúng cái cần (`NET_BIND_SERVICE`) |
| `readOnlyRootFilesystem: true` | container | Không ghi được filesystem của image |
| `seccompProfile`, `appArmorProfile` | pod/container | Xem [bài 03](03-system-hardening.md) |

Kiểm tra trong container:

```bash
kubectl exec restricted-ok -- id
kubectl exec restricted-ok -- touch /test           # Read-only file system
kubectl exec restricted-ok -- grep Cap /proc/1/status
```

Muốn policy chi tiết hơn PSA (bắt buộc label, cấm image tag `latest`…): dùng `ValidatingAdmissionPolicy`, Kyverno hoặc OPA Gatekeeper ([bài 05](05-supply-chain-security.md)).

## 2. Quản lý Secret

Rủi ro: Secret lưu trong etcd ở dạng **base64, không mã hóa**. Ai đọc được etcd hoặc file backup là đọc được secret.

Biện pháp:
1. RBAC: hạn chế `get/list/watch secrets` ([bài 02](02-cluster-hardening.md)).
2. Mount Secret dạng volume thay vì env (env dễ lộ qua log, `/proc/<pid>/environ`, crash dump).
3. **Mã hóa at rest** trong etcd.
4. Dùng hệ thống ngoài: KMS provider, External Secrets Operator, Vault, Secrets Store CSI Driver.

### Đọc secret thô từ etcd

```bash
ETCDCTL_API=3 etcdctl --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/apiserver-etcd-client.crt \
  --key=/etc/kubernetes/pki/apiserver-etcd-client.key \
  get /registry/secrets/default/db-pass | hexdump -C | head
# Chưa mã hóa: thấy rõ giá trị. Đã mã hóa: bắt đầu bằng k8s:enc:aescbc:v1:key1:
```

### Bật encryption at rest

```bash
head -c 32 /dev/urandom | base64          # sinh key 32 byte
mkdir -p /etc/kubernetes/enc
```

```yaml
# /etc/kubernetes/enc/enc.yaml
apiVersion: apiserver.config.k8s.io/v1
kind: EncryptionConfiguration
resources:
- resources:
  - secrets
  providers:
  - aescbc:                    # provider ĐẦU TIÊN dùng để mã hóa khi ghi
      keys:
      - name: key1
        secret: <base64-32-byte-key>
  - identity: {}               # để vẫn đọc được secret cũ chưa mã hóa
```

Sửa `/etc/kubernetes/manifests/kube-apiserver.yaml` (nhớ backup trước):

```yaml
spec:
  containers:
  - command:
    - kube-apiserver
    - --encryption-provider-config=/etc/kubernetes/enc/enc.yaml
    # ...
    volumeMounts:
    - name: enc
      mountPath: /etc/kubernetes/enc
      readOnly: true
  volumes:
  - name: enc
    hostPath:
      path: /etc/kubernetes/enc
      type: DirectoryOrCreate
```

Sau khi apiserver lên lại, **mã hóa lại toàn bộ secret cũ** (chỉ secret ghi mới mới được mã hóa):

```bash
kubectl get secrets -A -o json | kubectl replace -f -
```

Thứ tự providers:
- Provider đầu tiên dùng để **mã hóa**; mọi provider trong danh sách đều được thử khi **giải mã**.
- Đặt `identity: {}` lên **đầu** nghĩa là **không mã hóa** (lỗi hay gặp).
- Muốn bỏ mã hóa: đưa `identity` lên đầu, giữ `aescbc` phía sau, chạy lại lệnh replace.
- Provider: `identity`, `aescbc`, `aesgcm`, `secretbox`, `kms` (v2, khuyến nghị cho production vì key nằm ngoài node).

## 3. Cô lập workload

### Multi-tenancy

- Mỗi tenant một namespace, kèm: RBAC riêng, ResourceQuota, LimitRange, NetworkPolicy default deny, Pod Security `restricted`.
- Muốn cô lập mạnh hơn (tenant không tin nhau): node riêng (taint/nodeSelector), hoặc sandbox runtime, hoặc cluster riêng.

### Sandbox container với RuntimeClass

Container thường dùng chung kernel với host. Sandbox runtime thêm một lớp:
- **gVisor** (`runsc`): kernel viết bằng Go chạy ở user space, chặn syscall trước khi tới kernel thật.
- **Kata Containers**: mỗi pod chạy trong một VM nhẹ.

Node phải cài runtime và đăng ký handler trong containerd (`/etc/containerd/config.toml`, `[plugins."io.containerd.grpc.v1.cri".containerd.runtimes.runsc]` với `runtime_type = "io.containerd.runsc.v1"`). Đề thi thường đã cài sẵn, chỉ yêu cầu tạo RuntimeClass và gán cho pod.

```yaml
apiVersion: node.k8s.io/v1
kind: RuntimeClass
metadata:
  name: gvisor
handler: runsc                 # tên handler trong cấu hình containerd
---
apiVersion: v1
kind: Pod
metadata:
  name: sandboxed
spec:
  runtimeClassName: gvisor
  containers:
  - name: app
    image: nginx
```

Kiểm tra:

```bash
kubectl exec sandboxed -- dmesg          # gVisor in "Starting gVisor..."
kubectl exec sandboxed -- uname -r       # kernel khác host
```

Dạng câu hỏi: tạo RuntimeClass, sửa mọi pod/deployment trong namespace X dùng RuntimeClass đó.

## 4. Mã hóa pod-to-pod

Mặc định traffic giữa pod **không mã hóa**. Curriculum nêu hai cách: Cilium và Istio.

### Cilium: mã hóa trong suốt (WireGuard hoặc IPsec)

```bash
cilium install --set encryption.enabled=true --set encryption.type=wireguard
# hoặc với Helm: helm upgrade cilium cilium/cilium -n kube-system --reuse-values \
#   --set encryption.enabled=true --set encryption.type=wireguard
cilium status | grep -i encryption
cilium encrypt status
```

Cilium còn có **mutual authentication** theo policy:

```yaml
apiVersion: cilium.io/v2
kind: CiliumNetworkPolicy
metadata:
  name: require-mutual-auth
  namespace: prod
spec:
  endpointSelector:
    matchLabels: { app: backend }
  ingress:
  - fromEndpoints:
    - matchLabels: { app: frontend }
    authentication:
      mode: "required"
```

### Istio: mTLS

Sidecar Envoy (hoặc ztunnel ở ambient mode) tự mã hóa bằng mTLS. Bắt buộc mTLS (không cho plain text):

```yaml
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata:
  name: default
  namespace: prod              # đặt ở istio-system để áp dụng toàn mesh
spec:
  mtls:
    mode: STRICT               # PERMISSIVE: nhận cả plain text lẫn mTLS
```

```bash
kubectl label ns prod istio-injection=enabled      # sidecar mode
kubectl rollout restart deploy -n prod             # tạo lại pod để inject sidecar
istioctl x describe pod <pod> -n prod
```

---

## Bài tập thực hành

1. Gắn `enforce=baseline` và `warn=restricted` cho namespace `team`. Tạo pod `privileged: true` và quan sát lỗi.
2. Deployment `legacy` trong namespace `prod` (đã có `enforce=restricted`) không tạo được pod. Tìm thông báo lỗi và sửa deployment cho đạt chuẩn.
3. Bật encryption at rest với `aesgcm` cho Secret. Tạo secret mới, dùng `etcdctl` chứng minh nó đã mã hóa. Mã hóa lại toàn bộ secret cũ.
4. Đề cho file `EncryptionConfiguration` có `identity` ở đầu. Giải thích vấn đề và sửa.
5. Tạo RuntimeClass `sandbox` với handler `runsc`, cho mọi pod trong namespace `untrusted` dùng nó.
6. Bật mTLS STRICT cho namespace `prod` bằng Istio, hoặc bật WireGuard trong Cilium. Chứng minh pod ngoài mesh không gọi được service trong `prod`.

<details>
<summary>Gợi ý đáp án</summary>

1. `kubectl label ns team pod-security.kubernetes.io/enforce=baseline pod-security.kubernetes.io/warn=restricted`.
2. `kubectl describe rs -n prod` → `violates PodSecurity "restricted:latest"`, lỗi liệt kê từng trường thiếu. Thêm securityContext như mục 1.
3. Mục 2, `aesgcm` thay cho `aescbc`. Đọc etcd thấy tiền tố `k8s:enc:aesgcm:v1:`.
4. Provider đầu tiên dùng để ghi, `identity` = không mã hóa. Đưa `aescbc`/`aesgcm` lên đầu.
5. Mục 3; `kubectl patch deploy <d> -n untrusted -p '{"spec":{"template":{"spec":{"runtimeClassName":"sandbox"}}}}'`.
6. Mục 4. Pod không có sidecar gọi vào sẽ bị reset kết nối.

</details>

## Tài liệu chính thức

- [Pod Security Standards](https://kubernetes.io/docs/concepts/security/pod-security-standards/), [Pod Security Admission](https://kubernetes.io/docs/concepts/security/pod-security-admission/)
- [Configure a Security Context](https://kubernetes.io/docs/tasks/configure-pod-container/security-context/)
- [Good practices for Kubernetes Secrets](https://kubernetes.io/docs/concepts/security/secrets-good-practices/)
- [Encrypting Confidential Data at Rest](https://kubernetes.io/docs/tasks/administer-cluster/encrypt-data/)
- [Runtime Class](https://kubernetes.io/docs/concepts/containers/runtime-class/), [Multi-tenancy](https://kubernetes.io/docs/concepts/security/multi-tenancy/)
- [Cilium Transparent Encryption](https://docs.cilium.io/en/stable/security/network/encryption/), [Istio PeerAuthentication](https://istio.io/latest/docs/reference/config/security/peer_authentication/)
