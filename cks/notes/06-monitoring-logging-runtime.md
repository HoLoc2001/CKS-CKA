# CKS 06 – Monitoring, Logging & Runtime Security

**Domain:** Monitoring, Logging and Runtime Security (20%) · **Lộ trình:** [Tuần 5](../lo-trinh-cks.md)

Mục tiêu sau bài này:
- Dùng Falco để phát hiện hành vi bất thường; đọc, sửa và viết rule.
- Điều tra một container bị xâm nhập: tìm process, file, kết nối mạng, pod liên quan.
- Nhận diện các giai đoạn tấn công.
- Đảm bảo container bất biến (immutable) khi chạy.
- Bật và đọc Kubernetes audit log.

---

## 1. Phát hiện hành vi với Falco

Falco theo dõi **system call** (qua eBPF hoặc kernel module) và so với rule. Khi khớp, nó in ra một cảnh báo.

### File và lệnh

| Đường dẫn | Nội dung |
|---|---|
| `/etc/falco/falco.yaml` | Cấu hình chính: file rule nào được nạp, output ra đâu (stdout, file, syslog, http) |
| `/etc/falco/falco_rules.yaml` | Rule mặc định, **không sửa** file này |
| `/etc/falco/falco_rules.local.yaml` | Rule tự viết hoặc ghi đè, nạp sau rule mặc định |
| `/etc/falco/rules.d/` | Thư mục rule bổ sung |

```bash
systemctl list-units | grep falco            # tên service có thể là falco, falco-modern-bpf, falco-kmod…
systemctl restart falco-modern-bpf
journalctl -u falco-modern-bpf -f            # xem cảnh báo
grep -A3 file_output /etc/falco/falco.yaml   # bật ghi ra file
falco --list | grep container                # liệt kê field có thể dùng trong output
falco -r /etc/falco/falco_rules.local.yaml --dry-run   # kiểm tra cú pháp (tùy phiên bản)
```

Chạy Falco ở foreground trong một khoảng thời gian (khi đề yêu cầu thu thập kết quả):

```bash
systemctl stop falco-modern-bpf
timeout 60 falco -U | tee /tmp/falco.log     # -U: không buffer output
```

### Cấu trúc rule

```yaml
- macro: container
  condition: (container.id != host)

- list: shell_binaries
  items: [bash, sh, zsh, dash, ash]

- rule: Shell in container
  desc: Phát hiện shell được mở trong container
  condition: >
    spawned_process and container and proc.name in (shell_binaries)
  output: >
    Shell trong container (time=%evt.time user=%user.name container_id=%container.id
    container_name=%container.name pod=%k8s.pod.name ns=%k8s.ns.name cmd=%proc.cmdline)
  priority: WARNING
  tags: [container, shell]
```

Field hay dùng: `evt.time`, `evt.type`, `proc.name`, `proc.cmdline`, `proc.pname`, `user.name`, `user.uid`, `fd.name`, `container.id`, `container.name`, `container.image.repository`, `k8s.pod.name`, `k8s.ns.name`.

Macro có sẵn hay gặp: `spawned_process`, `container`, `open_write`, `open_read`, `outbound`, `inbound`.

### Dạng câu hỏi: sửa output của rule có sẵn

"Sửa rule *Terminal shell in container* để output có dạng `timestamp,container-id,user-name`."

1. Tìm rule: `grep -n "rule: Terminal shell in container" -A20 /etc/falco/falco_rules.yaml`.
2. Copy nguyên rule sang `falco_rules.local.yaml`, chỉ sửa `output` (định nghĩa lại rule cùng tên ở file nạp sau sẽ thay thế rule cũ). Falco mới hơn cũng hỗ trợ khóa `override` để chỉ thay một trường:

```yaml
- rule: Terminal shell in container
  output: "%evt.time,%container.id,%user.name"
  override:
    output: replace
```

3. Restart Falco, tạo hành vi (`kubectl exec -it <pod> -- sh`), xem log.

### Viết rule mới

```yaml
- rule: Write below etc in container
  desc: Ghi file dưới /etc trong container
  condition: open_write and container and fd.name startswith /etc
  output: "Ghi /etc (file=%fd.name cmd=%proc.cmdline pod=%k8s.pod.name container=%container.id)"
  priority: ERROR

- rule: Read shadow
  desc: Đọc /etc/shadow
  condition: open_read and container and fd.name = /etc/shadow
  output: "Đọc shadow (cmd=%proc.cmdline container=%container.id)"
  priority: CRITICAL
```

## 2. Phát hiện mối đe dọa và điều tra

Các tầng cần theo dõi: hạ tầng vật lý/node, ứng dụng, mạng, dữ liệu, người dùng, workload. Công cụ: Falco, Tetragon (Cilium), audit log, log ứng dụng, metric bất thường.

### Các giai đoạn tấn công (theo MITRE ATT&CK cho container)

| Giai đoạn | Ví dụ trong Kubernetes |
|---|---|
| Initial Access | Lỗ hổng ứng dụng, image độc hại, kubeconfig bị lộ |
| Execution | `kubectl exec`, tạo pod mới, chạy shell trong container |
| Persistence | Tạo CronJob, DaemonSet, static pod, sửa image |
| Privilege Escalation | Pod privileged, hostPath `/`, mount docker/containerd socket |
| Defense Evasion | Xóa log, đổi tên process, xóa pod sau khi xong |
| Credential Access | Đọc token SA, đọc Secret, gọi metadata `169.254.169.254` |
| Discovery | Gọi API liệt kê pod/secret, quét mạng |
| Lateral Movement | Dùng token SA gọi sang namespace khác |
| Impact | Đào coin, mã hóa dữ liệu, DoS |

### Điều tra trên node

```bash
# Container nào đang chạy, thuộc pod nào
crictl ps                                       # cột POD, POD ID
crictl inspect <container-id> | grep -m1 '"pid"'
crictl pods --id <pod-id>

# Process lạ: process đó đang làm gì
ps -ef --forest | less
ls -l /proc/<pid>/exe                           # binary thật
cat /proc/<pid>/cmdline | tr '\0' ' '
ls -l /proc/<pid>/fd                            # file đang mở
ss -tnp | grep <pid>                            # kết nối mạng
strace -f -p <pid> 2>&1 | head                 # syscall theo thời gian thực

# Tìm container đang mở một file / dùng một binary cụ thể
for c in $(crictl ps -q); do echo "== $c"; crictl exec $c ps 2>/dev/null | grep -i miner; done
```

Ánh xạ container ID ngược ra pod:

```bash
kubectl get pods -A -o jsonpath='{range .items[*]}{.metadata.namespace}/{.metadata.name}{"\t"}{.status.containerStatuses[*].containerID}{"\n"}{end}' | grep <container-id-prefix>
```

Xử lý: thường đề yêu cầu **scale deployment về 0** hoặc **xóa pod** vi phạm, và ghi tên pod/namespace vào một file.

## 3. Container bất biến khi chạy

Container bất biến = không thay đổi được sau khi khởi động: không cài thêm gói, không sửa binary.

```yaml
spec:
  containers:
  - name: app
    image: nginx:1.27
    securityContext:
      readOnlyRootFilesystem: true
      allowPrivilegeEscalation: false
      privileged: false
    volumeMounts:                      # chỉ mở ghi cho đúng chỗ cần
    - { name: cache, mountPath: /var/cache/nginx }
    - { name: run,   mountPath: /var/run }
  volumes:
  - { name: cache, emptyDir: {} }
  - { name: run,   emptyDir: {} }
```

Pod **không** bất biến nếu: `privileged: true`, chạy root với filesystem ghi được, `hostPath` ghi được, có shell và package manager. Dạng câu hỏi: "Tìm và xóa các pod không bất biến trong namespace X".

```bash
kubectl get pods -n X -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.spec.containers[*].securityContext}{"\n"}{end}'
```

Kỹ thuật tăng cường: image distroless (không shell), `startupProbe`/lệnh khởi động xóa shell và package manager khỏi container trước khi app chạy.

## 4. Kubernetes audit log

Audit log ghi lại **ai làm gì, lúc nào, với resource nào** qua apiserver.

### Level và stage

| Level | Ghi gì |
|---|---|
| `None` | Không ghi |
| `Metadata` | User, verb, resource, thời gian, không có body |
| `Request` | Metadata + body request |
| `RequestResponse` | Metadata + body request + body response |

Stage: `RequestReceived`, `ResponseStarted`, `ResponseComplete`, `Panic`. Thường bỏ `RequestReceived` cho gọn.

### Policy

Rule được xét **từ trên xuống, rule đầu tiên khớp được dùng**, nên đặt rule cụ thể lên trước.

```yaml
# /etc/kubernetes/audit/policy.yaml
apiVersion: audit.k8s.io/v1
kind: Policy
omitStages:
- "RequestReceived"
rules:
# Không ghi event và các request đọc của hệ thống
- level: None
  resources:
  - group: ""
    resources: ["events"]
- level: None
  users: ["system:kube-proxy"]
  verbs: ["watch"]

# Secret và ConfigMap: chỉ Metadata (không ghi nội dung secret!)
- level: Metadata
  resources:
  - group: ""
    resources: ["secrets", "configmaps"]

# Deployment trong namespace prod: ghi đầy đủ
- level: RequestResponse
  namespaces: ["prod"]
  resources:
  - group: "apps"
    resources: ["deployments"]

# Xóa pod/namespace: ghi body request
- level: Request
  verbs: ["delete"]
  resources:
  - group: ""
    resources: ["pods", "namespaces"]

# Còn lại: Metadata
- level: Metadata
```

### Bật trên apiserver

```yaml
# /etc/kubernetes/manifests/kube-apiserver.yaml (trích)
    - --audit-policy-file=/etc/kubernetes/audit/policy.yaml
    - --audit-log-path=/var/log/kubernetes/audit/audit.log
    - --audit-log-maxage=30          # số ngày giữ
    - --audit-log-maxbackup=10       # số file giữ
    - --audit-log-maxsize=100        # MB mỗi file
    volumeMounts:
    - { name: audit-policy, mountPath: /etc/kubernetes/audit/policy.yaml, readOnly: true }
    - { name: audit-log,    mountPath: /var/log/kubernetes/audit/ }
  volumes:
  - name: audit-policy
    hostPath: { path: /etc/kubernetes/audit/policy.yaml, type: File }
  - name: audit-log
    hostPath: { path: /var/log/kubernetes/audit/, type: DirectoryOrCreate }
```

Quên mount volume là lỗi phổ biến nhất: apiserver không tìm thấy file policy và không khởi động được.

### Đọc audit log

Mỗi dòng là một JSON event.

```bash
tail -f /var/log/kubernetes/audit/audit.log | jq -c '{user: .user.username, verb, uri: .requestURI, code: .responseStatus.code}'
# Ai đã xóa secret?
jq -c 'select(.objectRef.resource=="secrets" and .verb=="delete") | {user: .user.username, ns: .objectRef.namespace, name: .objectRef.name, time: .requestReceivedTimestamp}' /var/log/kubernetes/audit/audit.log
# Một ServiceAccount đã làm gì?
grep 'system:serviceaccount:prod:app' /var/log/kubernetes/audit/audit.log | jq -c '{verb, uri: .requestURI}'
```

Sửa policy xong phải **restart apiserver** để nạp lại (sửa nhẹ manifest, hoặc chuyển file ra rồi vào thư mục manifests).

---

## Bài tập thực hành

1. Cài Falco trên worker. Mở shell trong một pod và tìm cảnh báo tương ứng trong log.
2. Sửa rule *Terminal shell in container* để output dạng `%evt.time,%container.name,%user.name`. Ghi kết quả 30 giây vào `/opt/falco.log`.
3. Viết rule phát hiện process `apt`/`apk` chạy trong container. Tìm pod đang cài gói và scale deployment của nó về 0.
4. Một pod liên tục kết nối ra IP lạ. Dùng `crictl`, `/proc`, `ss` để tìm pod và namespace, ghi vào `/opt/suspicious.txt`.
5. Namespace `immutable` có 4 pod. Xóa những pod không bất biến (privileged hoặc không có `readOnlyRootFilesystem`).
6. Bật audit log: không ghi gì về `events`, ghi `Metadata` cho secret, `RequestResponse` cho deployments trong `prod`, `Metadata` cho phần còn lại. Giữ 5 file, mỗi file 50 MB.
7. Từ audit log, tìm user đã xóa secret `db-pass` trong namespace `prod`.

<details>
<summary>Gợi ý đáp án</summary>

1. Mục 1. `kubectl exec -it <pod> -- sh`, `journalctl -u falco* | grep -i shell`.
2. Copy rule sang `falco_rules.local.yaml` (hoặc dùng `override`), restart, `timeout 30 falco -U > /opt/falco.log` nếu cần chạy foreground.
3. `condition: spawned_process and container and proc.name in (apt, apt-get, apk)`; từ `container.id` tìm pod như mục 2.
4. Mục 2. `ss -tnp` thấy pid → `crictl ps` + `crictl inspect` ra container → pod.
5. Mục 3, kiểm tra `securityContext` từng pod.
6. Policy như mục 4, flag `--audit-log-maxbackup=5 --audit-log-maxsize=50`.
7. Lệnh `jq` ở mục 4.

</details>

## Tài liệu chính thức

- [Falco docs](https://falco.org/docs/), [Falco rules](https://falco.org/docs/concepts/rules/), [Supported fields](https://falco.org/docs/reference/rules/supported-fields/)
- [Auditing](https://kubernetes.io/docs/tasks/debug/debug-cluster/audit/)
- [Configure a Security Context](https://kubernetes.io/docs/tasks/configure-pod-container/security-context/)
- [MITRE ATT&CK Containers Matrix](https://attack.mitre.org/matrices/enterprise/containers/)
- [Debugging Kubernetes nodes with crictl](https://kubernetes.io/docs/tasks/debug/debug-cluster/crictl/)
