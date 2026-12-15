# CKA 06 – Troubleshooting

**Domain:** Troubleshooting (30%), nặng điểm nhất · **Lộ trình:** [Tuần 7](../lo-trinh-cka.md)

Mục tiêu sau bài này:
- Có một quy trình debug cố định và làm theo nó như phản xạ.
- Sửa được node `NotReady`, control plane hỏng, ứng dụng lỗi, Service/DNS lỗi.
- Đọc log ở mọi tầng: `kubectl logs`, `crictl`, `journalctl`, `/var/log/pods`.
- Theo dõi tài nguyên bằng `kubectl top`.

---

## 1. Quy trình chung

```
kubectl get (trạng thái) → describe (Events) → logs (--previous) → events toàn namespace
        → nếu nghi node/control plane: ssh vào node → systemctl/journalctl/crictl
```

```bash
kubectl get nodes
kubectl get pods -A -o wide | grep -v Running
kubectl describe pod <pod> -n <ns>                  # đọc phần Events ở cuối
kubectl logs <pod> -n <ns> [-c <container>]
kubectl logs <pod> --previous                       # log của lần chạy trước (container đã crash)
kubectl logs deploy/web --all-containers --since=10m
kubectl logs -l app=web --prefix --tail=50
kubectl get events -n <ns> --sort-by=.lastTimestamp
kubectl events -n <ns> --for pod/<pod>              # lệnh events mới, lọc theo object
kubectl get pod <pod> -o yaml                       # status.containerStatuses: lastState, reason, exitCode
```

## 2. Ứng dụng lỗi

| Trạng thái | Nguyên nhân thường gặp | Kiểm tra |
|---|---|---|
| `Pending` | Thiếu CPU/memory, taint không tolerate, nodeSelector/affinity không khớp, PVC chưa bind, ResourceQuota | `describe pod` → Events `FailedScheduling` |
| `ImagePullBackOff` / `ErrImagePull` | Sai tên/tag image, registry private thiếu `imagePullSecrets` | `describe pod` |
| `CrashLoopBackOff` | App thoát lỗi, sai command/args, thiếu ConfigMap/env, liveness probe sai | `logs --previous`, `describe` (Exit Code) |
| `CreateContainerConfigError` | ConfigMap/Secret được tham chiếu không tồn tại | `describe pod` |
| `OOMKilled` (exit 137) | Vượt memory limit | `describe pod` → Last State |
| `Running` nhưng `0/1 READY` | readinessProbe fail | `describe pod` → Readiness probe failed |
| `Terminating` mãi | Finalizer, node chết | `kubectl get pod -o yaml \| grep finalizers` |

Exit code hay gặp: `0` thoát bình thường, `1` lỗi ứng dụng, `126/127` không chạy được/không tìm thấy lệnh, `137` bị kill (SIGKILL, thường là OOM), `143` SIGTERM.

Debug bên trong pod:

```bash
kubectl exec -it <pod> -- sh
kubectl debug -it <pod> --image=busybox --target=<container>   # ephemeral container, chung process namespace
kubectl debug <pod> -it --copy-to=dbg --container=app -- sh   # bản sao pod để thử lệnh khác
kubectl run tmp --rm -it --image=nicolaka/netshoot -- bash     # công cụ mạng đầy đủ
```

## 3. Node `NotReady`

```bash
kubectl get nodes
kubectl describe node worker1        # Conditions: Ready, MemoryPressure, DiskPressure, PIDPressure
ssh worker1
sudo systemctl status kubelet
sudo journalctl -u kubelet -n 50 --no-pager
sudo journalctl -u kubelet -f
sudo systemctl status containerd
```

| Hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| kubelet `inactive (dead)` | Service bị stop/disable | `systemctl enable --now kubelet` |
| kubelet `activating (auto-restart)` liên tục | Sai config: đường dẫn cert sai, sai tên file, flag sai | Đọc `journalctl -u kubelet`, sửa `/var/lib/kubelet/config.yaml` hoặc `/etc/systemd/system/kubelet.service.d/10-kubeadm.conf`, rồi `systemctl daemon-reload && systemctl restart kubelet` |
| Log báo không kết nối được runtime | containerd chết | `systemctl restart containerd` |
| `DiskPressure` | Đĩa đầy | `df -h`, dọn `/var/log`, `crictl rmi --prune` |
| `NetworkPluginNotReady` | CNI chưa cài hoặc lỗi | Kiểm tra pod CNI ở `kube-system`, `/etc/cni/net.d/` |
| kubelet chạy nhưng không đăng ký được | Sai địa chỉ apiserver trong `/etc/kubernetes/kubelet.conf` | Sửa `server:` |

Xem kubelet chạy với những flag nào:

```bash
ps aux | grep [k]ubelet
cat /etc/systemd/system/kubelet.service.d/10-kubeadm.conf   # có thể ở /usr/lib/systemd/system/kubelet.service.d/
cat /var/lib/kubelet/kubeadm-flags.env
```

## 4. Control plane hỏng

Khi `kubectl` báo `The connection to the server ... was refused` hoặc treo, apiserver đang chết. Lúc này **kubectl vô dụng**, phải dùng `crictl` và log trên node.

```bash
ssh cp1
sudo crictl ps -a | grep -E 'apiserver|etcd|scheduler|controller'
sudo crictl logs <container-id>
ls /var/log/pods/                                   # log còn lại kể cả khi container đã bị xóa
sudo tail -50 /var/log/pods/kube-system_kube-apiserver-*/kube-apiserver/*.log
sudo journalctl -u kubelet | grep -i apiserver      # lỗi parse YAML của static pod hiện ở đây
```

Lỗi phổ biến trong đề:
- Sai tên/đường dẫn file cert, ví dụ `--etcd-cafile=/etc/kubernetes/pki/etcd/ca.crtt`.
- Sai tên flag hoặc giá trị (`--authorization-mode=Node,RBCA`).
- Sai cổng etcd (`--etcd-servers=https://127.0.0.1:2380` thay vì `2379`).
- YAML sai thụt lề → kubelet không parse được, container không bao giờ được tạo (`crictl ps -a` không thấy gì, phải xem `journalctl -u kubelet`).
- Sai image (`kube-scheduler:v1.37.99`) → `ImagePullBackOff`.

Scheduler hỏng → pod mới `Pending` mà Events **không có** dòng `FailedScheduling` nào. Controller-manager hỏng → Deployment tạo nhưng không ra ReplicaSet/pod, scale không có tác dụng.

Sau khi sửa manifest, đợi kubelet tạo lại pod (có thể mất 30–60 giây). Nếu muốn ép: chuyển file ra khỏi thư mục manifests rồi chuyển lại.

## 5. Service và mạng

```bash
# 1. Service có endpoint không?
kubectl get svc web -o wide
kubectl get endpointslices -l kubernetes.io/service-name=web
# 2. Selector có khớp?
kubectl get pods -l app=web
# 3. Gọi thẳng IP pod, rồi ClusterIP, rồi tên DNS
kubectl run t --rm -it --image=busybox -- sh
  wget -qO- -T2 http://<pod-ip>:8080
  wget -qO- -T2 http://<cluster-ip>:80
  wget -qO- -T2 http://web.default.svc.cluster.local
  nslookup web
# 4. NetworkPolicy có chặn không?
kubectl get netpol -A
# 5. kube-proxy và CNI có chạy không?
kubectl get pods -n kube-system -o wide | grep -E 'proxy|calico|cilium|flannel'
kubectl logs -n kube-system ds/kube-proxy
```

| Lỗi | Nguyên nhân |
|---|---|
| Gọi pod IP được, ClusterIP không được | kube-proxy lỗi, `targetPort` sai |
| Gọi IP được, tên không được | CoreDNS chết/scale 0, NetworkPolicy chặn UDP 53, `/etc/resolv.conf` sai |
| Pod khác node không gọi được nhau | CNI lỗi, firewall chặn giữa node |
| Service không endpoint | Selector sai, pod không Ready |

## 6. Theo dõi tài nguyên

```bash
kubectl top nodes
kubectl top pods -A --sort-by=memory
kubectl top pods -n prod --containers
kubectl top pod -l app=web --sort-by=cpu | head -2
# Ghi tên pod dùng nhiều CPU nhất vào file (dạng câu hỏi hay gặp)
kubectl top pod -n prod --sort-by=cpu --no-headers | head -1 | awk '{print $1}' > /opt/top-pod.txt
```

`kubectl top` cần metrics-server. Nếu báo `Metrics API not available`, kiểm tra deployment `metrics-server` trong `kube-system` (trong lab kubeadm thường cần flag `--kubelet-insecure-tls`).

## 7. Log và output của container

- Container ghi ra **stdout/stderr**, kubelet/runtime lưu ở `/var/log/pods/<ns>_<pod>_<uid>/<container>/` (symlink ở `/var/log/containers/`).
- `kubectl logs` đọc các file này, nên log mất khi pod bị xóa.
- App ghi log ra file trong container thì `kubectl logs` không thấy: dùng sidecar `tail -F` để đẩy ra stdout (xem [bài 03](03-workloads-scheduling.md)).

```bash
kubectl logs <pod> -f --timestamps
kubectl logs <pod> --since=1h | grep -i error > /opt/errors.log
crictl logs --tail 20 <container-id>
```

## 8. Lệnh JSONPath và custom-columns hay dùng

```bash
kubectl get nodes -o jsonpath='{.items[*].status.addresses[?(@.type=="InternalIP")].address}'
kubectl get pods -A -o custom-columns=NS:.metadata.namespace,NAME:.metadata.name,NODE:.spec.nodeName
kubectl get pods --sort-by=.status.containerStatuses[0].restartCount
kubectl get nodes -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.spec.taints}{"\n"}{end}'
```

---

## Bài tập "tự phá rồi tự sửa"

Làm trên cluster lab, mỗi bài nhờ người khác phá hoặc tự phá rồi để vài giờ sau mới sửa.

1. Sửa `--etcd-servers` trong `kube-apiserver.yaml` sang cổng 2380. Quan sát `kubectl`, tìm nguyên nhân bằng `crictl` và `/var/log/pods`, sửa lại.
2. Thêm một khoảng trắng sai vào `kube-scheduler.yaml`. Vì sao `crictl ps -a` không thấy container scheduler? Lỗi nằm ở log nào?
3. `systemctl stop kubelet && systemctl disable kubelet` trên worker1. Sau bao lâu node chuyển `NotReady`? Sửa lại.
4. Sửa đường dẫn `clientCAFile` trong `/var/lib/kubelet/config.yaml` thành file không tồn tại. Tìm lỗi trong `journalctl`.
5. Tạo pod với image `nginx:not-exist`, pod với `command: ["sh","-c","exit 1"]`, pod với memory limit 10Mi chạy `stress`. Ghi lại trạng thái và lý do của từng pod.
6. Đổi selector của Service sang `app=wrong`. Tìm lỗi chỉ bằng `kubectl`.
7. Scale CoreDNS về 0, rồi tạo NetworkPolicy default deny egress trong namespace `test`. Phân biệt hai lỗi DNS này.
8. Scale `kube-controller-manager` "về 0" bằng cách chuyển manifest ra ngoài. Tạo deployment mới và quan sát.
9. Tìm pod dùng nhiều memory nhất trong cluster và ghi `namespace/tên` vào `/opt/max-mem.txt`.

<details>
<summary>Gợi ý đáp án</summary>

1. `crictl logs` của apiserver báo lỗi kết nối etcd; sửa về `2379`.
2. kubelet không parse được YAML nên không tạo container; xem `journalctl -u kubelet | grep -i scheduler`.
3. Khoảng 40 giây (node-monitor-grace-period mặc định); `systemctl enable --now kubelet`.
4. `journalctl -u kubelet -n 30` báo `unable to load client CA file`.
5. `ImagePullBackOff`; `CrashLoopBackOff` (exit 1); `OOMKilled` (exit 137).
6. `kubectl get endpointslices` trống, so selector với label pod.
7. CoreDNS = 0: mọi namespace lỗi DNS. NetworkPolicy: chỉ namespace `test` lỗi, `kubectl get netpol -n test`.
8. Deployment có, nhưng `kubectl get rs` không thấy ReplicaSet.
9. `kubectl top pods -A --sort-by=memory --no-headers | head -1 | awk '{print $1"/"$2}'`.

</details>

## Tài liệu chính thức

- [Troubleshooting Applications](https://kubernetes.io/docs/tasks/debug/debug-application/)
- [Troubleshooting Clusters](https://kubernetes.io/docs/tasks/debug/debug-cluster/)
- [Debug Services](https://kubernetes.io/docs/tasks/debug/debug-application/debug-service/)
- [Debugging DNS Resolution](https://kubernetes.io/docs/tasks/administer-cluster/dns-debugging-resolution/)
- [Debugging with crictl](https://kubernetes.io/docs/tasks/debug/debug-cluster/crictl/)
- [kubectl Quick Reference](https://kubernetes.io/docs/reference/kubectl/quick-reference/)
