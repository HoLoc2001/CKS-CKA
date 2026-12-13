# Môi trường lab

Đề thi dùng cluster dựng bằng **kubeadm** trên Ubuntu với containerd, nên lab tốt nhất là tự dựng cluster kubeadm. Dùng kind/minikube được cho phần Workloads, Networking, nhưng **không đủ** cho phần upgrade cluster, etcd, sửa static pod, kubelet, AppArmor.

## Các lựa chọn

| Lựa chọn | Chi phí | Phù hợp |
|---|---|---|
| **Killercoda** (killercoda.com, có scenario CKA/CKS) | Miễn phí | Luyện nhanh trên trình duyệt, không cần cài gì |
| **VM local** (Vagrant + VirtualBox, hoặc Multipass) | Miễn phí, cần RAM ≥ 8 GB | Dựng cluster kubeadm 1 control plane + 2 worker |
| **Cloud VM** (AWS EC2, GCP, Azure…) | Vài USD/tháng nếu tắt khi không dùng | Giống môi trường thi nhất |
| **kind** | Miễn phí | Thử nhanh manifest, NetworkPolicy (cần CNI hỗ trợ như Calico) |
| **KodeKloud labs** | Theo gói khóa học | Lab có chấm điểm đi kèm bài giảng |

## Cấu hình đề xuất (VM local hoặc cloud)

- 3 máy Ubuntu 24.04 LTS: `cp1` (2 vCPU, 4 GB), `worker1`, `worker2` (2 vCPU, 2–4 GB).
- containerd + kubeadm/kubelet/kubectl cùng phiên bản với đề thi (hiện là v1.37), và giữ thêm một bản cũ hơn để luyện upgrade.
- CNI: Calico hoặc Cilium (hỗ trợ NetworkPolicy).

### Các bước dựng cluster tóm tắt

```bash
# Trên mọi node
sudo swapoff -a
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF
sudo modprobe overlay && sudo modprobe br_netfilter
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF
sudo sysctl --system
# Cài containerd (SystemdCgroup = true), rồi kubeadm, kubelet, kubectl
# theo https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/

# Trên control plane
sudo kubeadm init --pod-network-cidr=192.168.0.0/16
# Cài CNI (Calico/Cilium), rồi chạy lệnh join trên worker
```

## Công cụ cần cài cho CKS

| Công cụ | Dùng cho |
|---|---|
| kube-bench | CIS Benchmark |
| Trivy | Quét lỗ hổng image, SBOM |
| Kubesec, KubeLinter | Phân tích tĩnh manifest |
| Falco | Runtime security |
| AppArmor (`apparmor_parser`, `aa-status`) | System hardening |
| gVisor (`runsc`) | Sandbox container |
| cosign | Ký và verify image |
| Kyverno hoặc OPA Gatekeeper | Policy giới hạn registry, bắt buộc label… |
| etcdctl | Đọc secret thô để kiểm tra encryption |

## Danh sách bài lab theo chủ đề

### CKA
1. Dựng cluster kubeadm 3 node.
2. Upgrade cluster một minor version.
3. Backup / restore etcd.
4. Tạo user bằng CSR + RBAC.
5. Cài ứng dụng bằng Helm và Kustomize.
6. Rollout / rollback deployment, HPA.
7. Affinity, taint/toleration, ResourceQuota.
8. NetworkPolicy default deny + allow có chọn lọc.
9. Ingress và Gateway API (HTTPRoute).
10. PV/PVC/StorageClass.
11. Phá và sửa: kubelet, static pod, Service selector, CoreDNS.

### CKS
1. kube-bench và sửa cấu hình.
2. Chặn metadata endpoint bằng NetworkPolicy.
3. Hardening apiserver, ServiceAccount.
4. AppArmor + seccomp.
5. Pod Security Admission mức restricted.
6. Encryption at rest cho Secret.
7. RuntimeClass gVisor.
8. Trivy, Kubesec, KubeLinter.
9. Policy giới hạn registry, cosign.
10. Falco rule.
11. Audit policy.

Gợi ý: tạo thư mục `labs/cka/` và `labs/cks/` để lưu YAML và ghi chú của từng bài khi làm.
