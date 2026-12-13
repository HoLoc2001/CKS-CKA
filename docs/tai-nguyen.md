# Tài nguyên học

> Ưu tiên: **tài liệu chính thức + lab thực hành**. Khóa video chỉ để nắm khung, điểm thi đến từ số giờ gõ lệnh.

## Chính thức (miễn phí)

- Tài liệu Kubernetes: https://kubernetes.io/docs/ (được mở trong phòng thi, nên học cách tra cứu nhanh ở đây)
- Curriculum CNCF: https://github.com/cncf/curriculum
- Trang CKA: https://training.linuxfoundation.org/certification/certified-kubernetes-administrator-cka/
- Trang CKS: https://training.linuxfoundation.org/certification/certified-kubernetes-security-specialist/
- Candidate Handbook và FAQ của Linux Foundation (quy định phòng thi, danh sách trang được mở): https://docs.linuxfoundation.org/tc-docs/certification/

## Khóa học

| Khóa | Ghi chú |
|---|---|
| KodeKloud – CKA / CKS (Mumshad Mannambeth) | Phổ biến nhất, có lab chấm điểm và mock exam |
| Udemy – "Certified Kubernetes Administrator (CKA) with Practice Tests" | Cùng tác giả KodeKloud, hay giảm giá |
| Udemy – Kim Wüstkamp "Kubernetes CKS Full Course" | Tác giả Killer.sh, sát đề CKS |
| Linux Foundation LFS258 (CKA), LFS260 (CKS) | Khóa chính thức, có thể mua bundle kèm bài thi |

Chọn **một** khóa chính cho mỗi chứng chỉ, đừng học song song nhiều khóa.

## Luyện đề và lab

- **Killer.sh**: 2 phiên miễn phí kèm mỗi lần đăng ký thi. Đề khó hơn đề thật, rất sát giao diện thi.
- **Killercoda**: https://killercoda.com – scenario CKA/CKS miễn phí trên trình duyệt.
- **KodeKloud mock exams** (trong khóa học).

## Sách

- *Certified Kubernetes Administrator (CKA) Study Guide* – Benjamin Muschko (O'Reilly).
- *Certified Kubernetes Security Specialist (CKS) Study Guide* – Benjamin Muschko (O'Reilly).
- *Kubernetes the Hard Way* – Kelsey Hightower (GitHub, miễn phí): dựng cluster thủ công để hiểu sâu từng thành phần.

## Repo tham khảo trên GitHub

- https://github.com/cncf/curriculum
- https://github.com/kelseyhightower/kubernetes-the-hard-way
- Tìm thêm các repo bài tập với từ khóa `CKA exercises`, `CKS exercises` (kiểm tra ngày cập nhật vì curriculum đã đổi năm 2025).

## Tài liệu theo công cụ (CKS)

- Falco: https://falco.org/docs/
- Trivy: https://trivy.dev/
- kube-bench: https://github.com/aquasecurity/kube-bench
- AppArmor trong Kubernetes: https://kubernetes.io/docs/tutorials/security/apparmor/
- seccomp: https://kubernetes.io/docs/tutorials/security/seccomp/
- Pod Security Standards: https://kubernetes.io/docs/concepts/security/pod-security-standards/
- Audit: https://kubernetes.io/docs/tasks/debug/debug-cluster/audit/
- Encryption at rest: https://kubernetes.io/docs/tasks/administer-cluster/encrypt-data/
- gVisor: https://gvisor.dev/docs/
- Kubesec: https://kubesec.io/
- KubeLinter: https://docs.kubelinter.io/
- cosign: https://docs.sigstore.dev/
