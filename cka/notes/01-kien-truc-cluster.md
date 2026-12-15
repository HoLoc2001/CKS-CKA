# CKA 01 – Kiến trúc cluster, kubeadm, vòng đời cluster

**Domain:** Cluster Architecture, Installation & Configuration (25%) · **Lộ trình:** [Tuần 1–2](../lo-trinh-cka.md)

Mục tiêu sau bài này:
- Giải thích được từng thành phần của control plane và worker node làm gì.
- Tự dựng cluster bằng kubeadm, join node, nâng cấp cluster.
- Backup và restore etcd không cần nhìn tài liệu.
- Hiểu CRI, CNI, CSI và control plane HA.

---

## 1. Kiến trúc tổng quan

```
                 ┌────────────── Control plane ──────────────┐
 kubectl ──────▶ │ kube-apiserver ◀──▶ etcd                  │
                 │      ▲    ▲                               │
                 │      │    └── kube-scheduler              │
                 │      └─────── kube-controller-manager     │
                 └──────▲────────────────────────────────────┘
                        │ (HTTPS 6443)
        ┌───────────────┴───────────────┐
        │ Worker node                   │
        │ kubelet ──▶ containerd (CRI)  │
        │ kube-proxy (iptables/ipvs/nft)│
        │ CNI plugin (Calico, Cilium…)  │
        └───────────────────────────────┘
```

| Thành phần | Vai trò | Chạy dưới dạng (kubeadm) |
|---|---|---|
| kube-apiserver | Cổng vào duy nhất của cluster, xác thực, phân quyền, admission, ghi vào etcd | Static pod |
| etcd | Kho key-value lưu toàn bộ trạng thái cluster | Static pod |
| kube-scheduler | Chọn node cho pod chưa có `nodeName` | Static pod |
| kube-controller-manager | Chạy các vòng điều khiển (Deployment, ReplicaSet, Node, Job…) | Static pod |
| kubelet | Agent trên mọi node, tạo container qua CRI, báo cáo trạng thái | **Service systemd** |
| kube-proxy | Lập trình rule mạng cho Service | DaemonSet |
| CoreDNS | DNS nội bộ cluster | Deployment |

Điều quan trọng cho bài thi: **kubelet là service systemd**, còn các thành phần control plane là **static pod** do kubelet đọc từ `/etc/kubernetes/manifests/`. Sửa file trong thư mục này thì kubelet tự tạo lại pod, không cần `kubectl apply`.

```bash
ls /etc/kubernetes/manifests/
# etcd.yaml  kube-apiserver.yaml  kube-controller-manager.yaml  kube-scheduler.yaml

# Đường dẫn manifest tĩnh được khai báo trong cấu hình kubelet
grep staticPodPath /var/lib/kubelet/config.yaml

systemctl status kubelet
kubectl get pods -n kube-system -o wide
```

### Các file quan trọng trên control plane (kubeadm)

| Đường dẫn | Nội dung |
|---|---|
| `/etc/kubernetes/manifests/` | Manifest static pod |
| `/etc/kubernetes/pki/` | CA và cert của apiserver, front-proxy, sa.key/sa.pub |
| `/etc/kubernetes/pki/etcd/` | CA và cert của etcd |
| `/etc/kubernetes/admin.conf` | Kubeconfig quyền admin |
| `/etc/kubernetes/kubelet.conf` | Kubeconfig của kubelet |
| `/var/lib/kubelet/config.yaml` | KubeletConfiguration |
| `/var/lib/etcd` | Dữ liệu etcd (mặc định) |

## 2. Extension interfaces: CRI, CNI, CSI

- **CRI (Container Runtime Interface):** kubelet nói chuyện với runtime qua gRPC. Runtime phổ biến: **containerd**, CRI-O. Socket: `unix:///run/containerd/containerd.sock`. Công cụ debug: `crictl`.
- **CNI (Container Network Interface):** plugin gán IP cho pod và nối mạng giữa các node. File cấu hình ở `/etc/cni/net.d/`, binary ở `/opt/cni/bin/`. Không có CNI thì node ở trạng thái `NotReady`.
- **CSI (Container Storage Interface):** driver lưu trữ (EBS, Ceph, NFS…) cài như pod, Kubernetes gọi qua chuẩn CSI để tạo và mount volume.

```bash
crictl ps                 # liệt kê container đang chạy (thay cho docker ps)
crictl ps -a              # cả container đã thoát
crictl logs <container-id>
crictl pods
crictl images
cat /etc/crictl.yaml      # runtime-endpoint
ls /etc/cni/net.d/
```

## 3. Chuẩn bị hạ tầng

Trên **mọi node** trước khi chạy kubeadm:

```bash
# 1. Tắt swap (hoặc cấu hình kubelet cho phép swap, nhưng đề thi dùng mặc định)
sudo swapoff -a
sudo sed -i '/ swap / s/^/#/' /etc/fstab

# 2. Kernel module và sysctl
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF
sudo modprobe overlay
sudo modprobe br_netfilter

cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF
sudo sysctl --system

# 3. containerd với systemd cgroup driver
sudo apt-get install -y containerd
sudo mkdir -p /etc/containerd
containerd config default | sudo tee /etc/containerd/config.toml
sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml
sudo systemctl restart containerd

# 4. kubeadm, kubelet, kubectl từ pkgs.k8s.io (mỗi minor version một repo)
K8S=v1.37
curl -fsSL https://pkgs.k8s.io/core:/stable:/$K8S/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
echo "deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/$K8S/deb/ /" | sudo tee /etc/apt/sources.list.d/kubernetes.list
sudo apt-get update
sudo apt-get install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl
sudo systemctl enable --now kubelet
```

> Ghi nhớ: repo `pkgs.k8s.io` **tách theo minor version**. Muốn cài hoặc nâng lên minor mới, phải sửa `v1.xx` trong `/etc/apt/sources.list.d/kubernetes.list` rồi `apt-get update`.

## 4. Dựng cluster bằng kubeadm

```bash
# Trên control plane
sudo kubeadm init \
  --pod-network-cidr=192.168.0.0/16 \
  --apiserver-advertise-address=<IP-cp1> \
  --kubernetes-version=v1.37.0

mkdir -p $HOME/.kube
sudo cp /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config

# Cài CNI, ví dụ Calico (xem bản mới nhất trên docs của Calico)
kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/<version>/manifests/calico.yaml

# Lấy lệnh join (token mặc định hết hạn sau 24 giờ)
kubeadm token create --print-join-command
```

```bash
# Trên worker
sudo kubeadm join <IP-cp1>:6443 --token <token> \
  --discovery-token-ca-cert-hash sha256:<hash>
```

Có thể dùng file cấu hình thay cho flag:

```yaml
# kubeadm-config.yaml
apiVersion: kubeadm.k8s.io/v1beta4
kind: ClusterConfiguration
kubernetesVersion: v1.37.0
controlPlaneEndpoint: "k8s-lb.example.com:6443"   # cần cho HA
networking:
  podSubnet: 192.168.0.0/16
  serviceSubnet: 10.96.0.0/12
---
apiVersion: kubelet.config.k8s.io/v1beta1
kind: KubeletConfiguration
cgroupDriver: systemd
```

```bash
sudo kubeadm init --config kubeadm-config.yaml
```

## 5. Kubeconfig và context

```bash
kubectl config view                        # xem kubeconfig (ẩn cert)
kubectl config get-contexts
kubectl config current-context
kubectl config use-context <ctx>           # đề thi bắt đầu mỗi câu bằng lệnh này
kubectl config set-context --current --namespace=dev
kubectl --kubeconfig /etc/kubernetes/admin.conf get nodes
```

Một kubeconfig gồm 3 phần: `clusters` (địa chỉ + CA), `users` (cert/token), `contexts` (ghép cluster + user + namespace).

## 6. Nâng cấp cluster (kubeadm upgrade)

Quy tắc:
- Chỉ nâng **một minor version** mỗi lần (1.36 → 1.37, không nhảy 1.35 → 1.37).
- Control plane trước, worker sau.
- kubelet không được mới hơn kube-apiserver.

### Control plane đầu tiên

```bash
# 1. Đổi repo sang minor mới (nếu cần)
sudo sed -i 's/v1.36/v1.37/' /etc/apt/sources.list.d/kubernetes.list
sudo apt-get update
apt-cache madison kubeadm | head            # xem các bản có sẵn

# 2. Nâng kubeadm
sudo apt-mark unhold kubeadm
sudo apt-get install -y kubeadm='1.37.1-*'
sudo apt-mark hold kubeadm
kubeadm version

# 3. Kiểm tra và áp dụng
sudo kubeadm upgrade plan
sudo kubeadm upgrade apply v1.37.1

# 4. Drain, nâng kubelet + kubectl, uncordon
kubectl drain cp1 --ignore-daemonsets
sudo apt-mark unhold kubelet kubectl
sudo apt-get install -y kubelet='1.37.1-*' kubectl='1.37.1-*'
sudo apt-mark hold kubelet kubectl
sudo systemctl daemon-reload
sudo systemctl restart kubelet
kubectl uncordon cp1
```

Control plane thứ hai trở đi: dùng `sudo kubeadm upgrade node` thay cho `upgrade apply`.

### Worker

```bash
# Từ máy có kubectl
kubectl drain worker1 --ignore-daemonsets --delete-emptydir-data

# Trên worker1
sudo sed -i 's/v1.36/v1.37/' /etc/apt/sources.list.d/kubernetes.list && sudo apt-get update
sudo apt-mark unhold kubeadm && sudo apt-get install -y kubeadm='1.37.1-*' && sudo apt-mark hold kubeadm
sudo kubeadm upgrade node
sudo apt-mark unhold kubelet kubectl
sudo apt-get install -y kubelet='1.37.1-*' kubectl='1.37.1-*'
sudo apt-mark hold kubelet kubectl
sudo systemctl daemon-reload && sudo systemctl restart kubelet

# Từ máy có kubectl
kubectl uncordon worker1
kubectl get nodes          # cột VERSION hiển thị phiên bản kubelet
```

### drain, cordon, uncordon

| Lệnh | Tác dụng |
|---|---|
| `kubectl cordon node1` | Đánh dấu không nhận pod mới (pod cũ vẫn chạy) |
| `kubectl drain node1 --ignore-daemonsets` | Cordon + evict toàn bộ pod (tôn trọng PodDisruptionBudget) |
| `kubectl uncordon node1` | Cho phép nhận pod trở lại |

Drain bị kẹt thường vì: pod không thuộc controller nào (cần `--force`), pod dùng emptyDir (cần `--delete-emptydir-data`), hoặc PDB không cho evict.

## 7. etcd: backup và restore

Đây gần như là câu chắc chắn có trong đề. Lấy thông tin endpoint và cert từ manifest:

```bash
grep -E 'listen-client-urls|cert-file|key-file|trusted-ca-file|data-dir' /etc/kubernetes/manifests/etcd.yaml
```

### Backup

```bash
ETCDCTL_API=3 etcdctl \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  snapshot save /opt/etcd-backup.db

etcdutl snapshot status /opt/etcd-backup.db -w table   # kiểm tra file
```

### Restore

Restore là thao tác **offline trên file**, không cần cert:

```bash
# Từ etcd 3.5 khuyến nghị etcdutl; etcdctl snapshot restore vẫn chạy nhưng đã deprecated
etcdutl snapshot restore /opt/etcd-backup.db --data-dir /var/lib/etcd-restore
# hoặc: ETCDCTL_API=3 etcdctl snapshot restore /opt/etcd-backup.db --data-dir /var/lib/etcd-restore
```

Sau đó trỏ etcd sang thư mục mới. Cách gọn nhất là sửa **hostPath** của volume dữ liệu trong `etcd.yaml`:

```yaml
# /etc/kubernetes/manifests/etcd.yaml (trích)
  volumes:
  - hostPath:
      path: /var/lib/etcd-restore     # trước đây là /var/lib/etcd
      type: DirectoryOrCreate
    name: etcd-data
```

Khi đổi `hostPath` thì không cần đổi `--data-dir` (vì trong container vẫn mount vào `/var/lib/etcd`). Nếu bạn đổi `--data-dir` thì phải đổi cả `mountPath` cho khớp.

```bash
# Chờ etcd và apiserver khởi động lại (1–2 phút)
watch crictl ps
kubectl get pods -A
```

Mẹo an toàn: trước khi restore có thể tạm chuyển các manifest ra khỏi `/etc/kubernetes/manifests/` để dừng apiserver, restore xong thì chuyển lại.

## 8. Control plane HA

Hai mô hình:

| Stacked etcd | External etcd |
|---|---|
| etcd chạy cùng node control plane | etcd là cụm riêng |
| Ít máy hơn, dễ dựng | Mất một control plane không mất một thành viên etcd |
| Tối thiểu 3 control plane | Tối thiểu 3 control plane + 3 etcd |

Thành phần cần có:
- **Load balancer** (HAProxy, kube-vip, LB của cloud) phía trước các apiserver, khai báo bằng `--control-plane-endpoint`.
- Số thành viên etcd **lẻ** (3, 5) để giữ quorum: cụm 3 chịu được mất 1, cụm 5 chịu được mất 2.
- kube-scheduler và kube-controller-manager chạy trên mọi control plane nhưng dùng **leader election**, chỉ một bản hoạt động tại một thời điểm.

```bash
sudo kubeadm init --control-plane-endpoint "lb.example.com:6443" --upload-certs \
  --pod-network-cidr=192.168.0.0/16
# Join control plane thứ 2, 3:
sudo kubeadm join lb.example.com:6443 --token ... \
  --discovery-token-ca-cert-hash sha256:... \
  --control-plane --certificate-key <key>

# Kiểm tra thành viên etcd
ETCDCTL_API=3 etcdctl --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key member list -w table
```

## 9. Certificate

```bash
sudo kubeadm certs check-expiration     # cert mặc định hết hạn sau 1 năm, CA 10 năm
sudo kubeadm certs renew all            # sau đó restart các static pod
sudo kubeadm certs renew apiserver

# Xem chi tiết một cert
openssl x509 -in /etc/kubernetes/pki/apiserver.crt -noout -text | grep -A1 -E 'Not After|Subject Alternative'
```

`kubeadm upgrade apply` tự động gia hạn cert.

---

## Bài tập thực hành

1. Liệt kê tất cả static pod trên control plane và cho biết file manifest của kube-scheduler nằm ở đâu.
2. Join thêm một worker mới vào cluster khi token cũ đã hết hạn.
3. Backup etcd ra `/opt/backup/etcd.db`. Tạo namespace `test-restore`, rồi restore bản backup và xác nhận namespace đó biến mất.
4. Nâng cấp control plane và một worker lên patch/minor mới. Ghi lại thứ tự lệnh.
5. Drain `worker2` trong khi có một pod chạy không qua Deployment. Lệnh drain báo lỗi gì, xử lý thế nào?
6. Kiểm tra ngày hết hạn của cert apiserver bằng hai cách (kubeadm và openssl).
7. Trên worker, tìm đường dẫn socket của container runtime mà kubelet đang dùng.

<details>
<summary>Gợi ý đáp án</summary>

1. `ls /etc/kubernetes/manifests/`, `grep staticPodPath /var/lib/kubelet/config.yaml`.
2. `kubeadm token create --print-join-command` trên control plane, chạy lệnh in ra trên worker.
3. Xem mục 7. Sau restore, `kubectl get ns test-restore` phải báo NotFound.
4. Xem mục 6.
5. Lỗi `cannot delete Pods that declare no controller`; thêm `--force` (pod sẽ mất hẳn).
6. `kubeadm certs check-expiration` và `openssl x509 -in /etc/kubernetes/pki/apiserver.crt -noout -enddate`.
7. `grep containerRuntimeEndpoint /var/lib/kubelet/config.yaml` hoặc `ps aux | grep kubelet`, hoặc `cat /etc/crictl.yaml`.

</details>

## Tài liệu chính thức

- [Cluster components](https://kubernetes.io/docs/concepts/overview/components/)
- [Installing kubeadm](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/)
- [Upgrading kubeadm clusters](https://kubernetes.io/docs/tasks/administer-cluster/kubeadm/kubeadm-upgrade/)
- [Operating etcd clusters](https://kubernetes.io/docs/tasks/administer-cluster/configure-upgrade-etcd/)
- [Creating HA clusters with kubeadm](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/high-availability/)
- [Certificate management with kubeadm](https://kubernetes.io/docs/tasks/administer-cluster/kubeadm/kubeadm-certs/)
