# Tài liệu học CKA

Ghi chú kiến thức theo **curriculum CKA v1.37** (kiểm tra tại [cncf/curriculum](https://github.com/cncf/curriculum) tháng 12/2026). Mỗi bài có: giải thích, lệnh `kubectl`, YAML mẫu, bài tập thực hành và gợi ý đáp án, và link tài liệu chính thức (được phép mở kubernetes.io trong lúc thi).

| Bài | Domain (tỉ trọng) | Tuần trong [lộ trình](../lo-trinh-cka.md) |
|---|---|---|
| [01 – Kiến trúc cluster, kubeadm, vòng đời cluster](01-kien-truc-cluster.md) | Cluster Architecture, Installation & Configuration (25%) | 1–2 |
| [02 – RBAC, Helm, Kustomize, CRD và Operator](02-rbac-helm-kustomize-crd.md) | Cluster Architecture, Installation & Configuration (25%) | 3 |
| [03 – Workloads & Scheduling](03-workloads-scheduling.md) | Workloads & Scheduling (15%) | 4 |
| [04 – Services & Networking](04-services-networking.md) | Services & Networking (20%) | 5 |
| [05 – Storage](05-storage.md) | Storage (10%) | 6 |
| [06 – Troubleshooting](06-troubleshooting.md) | Troubleshooting (30%) | 7 |

## Đối chiếu với curriculum

| Năng lực trong curriculum | Bài |
|---|---|
| Manage role based access control (RBAC) | 02 |
| Prepare underlying infrastructure for installing a Kubernetes cluster | 01 |
| Create and manage Kubernetes clusters using kubeadm | 01 |
| Manage the lifecycle of Kubernetes clusters | 01 |
| Implement and configure a highly-available control plane | 01 |
| Use Helm and Kustomize to install cluster components | 02 |
| Understand extension interfaces (CNI, CSI, CRI, etc.) | 01 |
| Understand CRDs, install and configure operators | 02 |
| Understand application deployments, rolling update and rollbacks | 03 |
| Use ConfigMaps and Secrets to configure applications | 03 |
| Configure workload autoscaling | 03 |
| Understand the primitives used to create robust, self-healing deployments | 03 |
| Configure Pod admission and scheduling (limits, node affinity, etc.) | 03 |
| Understand connectivity between Pods | 04 |
| Define and enforce Network Policies | 04 |
| Use ClusterIP, NodePort, LoadBalancer service types and endpoints | 04 |
| Use the Gateway API to manage Ingress traffic | 04 |
| Know how to use Ingress controllers and Ingress resources | 04 |
| Understand and use CoreDNS | 04 |
| Implement storage classes and dynamic volume provisioning | 05 |
| Configure volume types, access modes and reclaim policies | 05 |
| Manage persistent volumes and persistent volume claims | 05 |
| Troubleshoot clusters and nodes | 06 |
| Troubleshoot cluster components | 06 |
| Monitor cluster and application resource usage | 06 |
| Manage and evaluate container output streams | 06 |
| Troubleshoot services and networking | 06 |

## Cách học mỗi bài

1. Đọc phần giải thích một lượt (30–45 phút).
2. Gõ lại **mọi** lệnh và YAML trên cluster lab (xem [labs/README.md](../../labs/README.md)), đừng copy-paste.
3. Làm phần bài tập **không nhìn** gợi ý, bấm giờ. Mục tiêu: mỗi bài dưới 6–8 phút.
4. Lưu YAML và ghi chú của mình vào `labs/cka/`.
5. Cuối tuần, làm lại các bài tập đã sai.

Sau khi đỗ CKA, chuyển sang [tài liệu CKS](../../cks/notes/README.md).
