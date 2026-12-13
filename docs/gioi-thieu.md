# Giới thiệu CKA và CKS

> Cập nhật: tháng 12/2026, theo trang chính thức của Linux Foundation và CNCF.

## 1. Bức tranh chung

CNCF (Cloud Native Computing Foundation) và Linux Foundation cấp 5 chứng chỉ Kubernetes:

| Chứng chỉ | Loại | Đối tượng |
|---|---|---|
| KCNA | Trắc nghiệm, nhập môn | Người mới |
| KCSA | Trắc nghiệm, nhập môn bảo mật | Người mới về bảo mật |
| CKAD | Thực hành | Developer triển khai ứng dụng |
| **CKA** | Thực hành | Admin / DevOps / SRE vận hành cluster |
| **CKS** | Thực hành | Chuyên về bảo mật cluster, cần CKA trước |

Đỗ đủ cả 5 chứng chỉ thì được danh hiệu **Kubestronaut**. CKA và CKS là hai chứng chỉ "khó và được giá" nhất vì thi hoàn toàn bằng thực hành, không có trắc nghiệm.

## 2. Format thi chung của CKA và CKS

- **Thi online có giám sát** (proctored) qua trình duyệt PSI Secure Browser, cần webcam, micro, phòng riêng và bàn trống.
- **Performance-based**: bạn nhận một loạt bài (thường 15–20 câu), mỗi câu yêu cầu làm việc thật trên một cluster qua terminal Linux.
- **Thời gian**: 2 giờ.
- **Được mở tài liệu**: chỉ trong trình duyệt của môi trường thi, giới hạn ở các trang chính thức như `kubernetes.io/docs`, `kubernetes.io/blog` và một số trang công cụ liên quan (danh sách chính xác xem trong Candidate Handbook).
- **Mỗi câu có trọng số khác nhau** (thường 4–13%), có tính điểm từng phần.
- **Lệ phí gồm**: 1 lần thi lại miễn phí và 2 phiên thi thử **Killer.sh** (mỗi phiên dùng được 36 giờ, đề khó hơn đề thật).
- **Thời hạn đăng ký**: sau khi mua, bạn có 12 tháng để đặt lịch và thi.
- **Hiệu lực chứng chỉ**: 2 năm.
- **Kết quả**: gửi qua email trong khoảng 24 giờ.

## 3. CKA – Certified Kubernetes Administrator

| Mục | Thông tin |
|---|---|
| Thời lượng | 2 giờ |
| Điểm đỗ | 66% |
| Phiên bản Kubernetes | v1.37 |
| Điều kiện | Không có |
| Lệ phí | 445 USD (chỉ thi) · 625 USD (kèm THRIVE-ONE 1 năm) · 645 USD (kèm khóa LFS258) |

### Domain và tỉ trọng

| Domain | Tỉ trọng | Nội dung chính |
|---|---|---|
| **Troubleshooting** | **30%** | Xử lý sự cố cluster và node; xử lý sự cố các thành phần control plane; theo dõi tài nguyên cluster và ứng dụng; quản lý và đọc log container; xử lý sự cố service và network |
| **Cluster Architecture, Installation & Configuration** | **25%** | RBAC; chuẩn bị hạ tầng; tạo và quản lý cluster bằng kubeadm; vòng đời cluster (upgrade); control plane HA; dùng Helm và Kustomize để cài thành phần; hiểu CNI, CSI, CRI; CRD và Operator |
| **Services & Networking** | **20%** | Kết nối giữa các Pod; NetworkPolicy; Service ClusterIP/NodePort/LoadBalancer và Endpoints; **Gateway API**; Ingress controller và Ingress; CoreDNS |
| **Workloads & Scheduling** | **15%** | Deployment, rolling update, rollback; ConfigMap, Secret; autoscaling (HPA); cơ chế self-healing; admission và scheduling Pod (requests/limits, node affinity, taint/toleration…) |
| **Storage** | **10%** | StorageClass và dynamic provisioning; volume types, access modes, reclaim policy; PV và PVC |

Nhận xét: **Troubleshooting chiếm gần 1/3 số điểm**, và từ đợt cập nhật 2025, đề CKA có thêm Helm, Kustomize, Gateway API, CRD/Operator, nên đừng học theo tài liệu cũ.

## 4. CKS – Certified Kubernetes Security Specialist

| Mục | Thông tin |
|---|---|
| Thời lượng | 2 giờ |
| Điểm đỗ | 67% |
| Phiên bản Kubernetes | v1.37 |
| Điều kiện | **Phải đỗ CKA trước khi thi CKS** (CKA còn hiệu lực) |
| Lệ phí | 445 USD (chỉ thi) · 625 USD (kèm THRIVE-ONE) · 645 USD (kèm khóa LFS260) |

### Domain và tỉ trọng

| Domain | Tỉ trọng | Nội dung chính |
|---|---|---|
| **Cluster Setup** | 15% | NetworkPolicy giới hạn truy cập; dùng CIS Benchmark (kube-bench) để rà cấu hình etcd, kubelet, kube-apiserver…; Ingress có TLS; bảo vệ node metadata và endpoint; kiểm tra checksum binary trước khi triển khai |
| **Cluster Hardening** | 15% | RBAC tối thiểu quyền; ServiceAccount (tắt automount, hạn chế quyền); hạn chế truy cập Kubernetes API; nâng cấp Kubernetes để vá lỗ hổng |
| **System Hardening** | 10% | Giảm bề mặt tấn công của OS; IAM tối thiểu quyền; hạn chế truy cập mạng ra ngoài; AppArmor, seccomp |
| **Minimize Microservice Vulnerabilities** | 20% | Pod Security Standards / Pod Security Admission; quản lý Secret (kể cả mã hóa etcd); cô lập: multi-tenancy, sandbox (gVisor/Kata qua RuntimeClass); mã hóa traffic pod-to-pod (Cilium, Istio) |
| **Supply Chain Security** | 20% | Giảm kích thước base image; SBOM, CI/CD, artifact repository; chỉ cho phép registry tin cậy, ký và xác minh image; phân tích tĩnh (Kubesec, KubeLinter); quét lỗ hổng image (Trivy) |
| **Monitoring, Logging & Runtime Security** | 20% | Phát hiện hành vi bất thường (Falco); điều tra tấn công; container bất biến (readOnlyRootFilesystem…); audit log của Kubernetes |

## 5. Chi phí và cách tiết kiệm

- Giá niêm yết: **445 USD / bài**, tổng ~890 USD cho cả CKA và CKS.
- **Linux Foundation giảm giá thường xuyên** (30–50%) vào các dịp như Cyber Monday, cuối năm, KubeCon. Đang là tháng 12, nên canh đợt giảm giá cuối năm.
- Có các **gói bundle** (CKA + CKS, hoặc gói Kubestronaut 5 bài) rẻ hơn mua lẻ.
- Mua xong có 12 tháng để thi, nên có thể mua lúc giảm giá rồi học sau.
- **CARE**: đỗ CKS sẽ gia hạn luôn hiệu lực của CKA.

## 6. Vì sao học CKA trước rồi CKS

1. CKS **bắt buộc** có CKA.
2. Đề CKS giả định bạn đã thành thạo kubectl, kubeadm, sửa manifest static pod, đọc log; nếu chưa nhanh tay thì gần như không kịp giờ.
3. Phần lớn kiến thức CKA (RBAC, NetworkPolicy, upgrade cluster, etcd) được dùng lại ở mức sâu hơn trong CKS.

Khuyến nghị: thi CKS trong vòng **1–3 tháng** sau CKA, khi tay vẫn còn quen.

## Nguồn

- https://training.linuxfoundation.org/certification/certified-kubernetes-administrator-cka/
- https://training.linuxfoundation.org/certification/certified-kubernetes-security-specialist/
- https://www.cncf.io/certification/cka/
- https://training.linuxfoundation.org/blog/expanding-care-passing-cks-can-now-extend-your-cka-certification/
- https://github.com/cncf/curriculum
