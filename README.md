# Lộ trình học và thi CKA → CKS

Repo này ghi lại lộ trình tự học để thi hai chứng chỉ Kubernetes của CNCF / Linux Foundation:

- **CKA** – Certified Kubernetes Administrator (quản trị cluster)
- **CKS** – Certified Kubernetes Security Specialist (bảo mật cluster)

> Thông tin kỳ thi được kiểm tra trên trang chính thức vào **tháng 12/2026**. Curriculum có thể thay đổi theo từng phiên bản Kubernetes, luôn đối chiếu lại với [CNCF Curriculum](https://github.com/cncf/curriculum) và trang của Linux Foundation trước khi đăng ký thi.

## Tóm tắt nhanh

| | CKA | CKS |
|---|---|---|
| Hình thức | Thi online có giám sát, làm bài thực hành trên command line | Giống CKA |
| Thời lượng | 2 giờ | 2 giờ |
| Điểm đỗ | 66% | 67% |
| Phiên bản Kubernetes | v1.37 (cập nhật 4–8 tuần sau mỗi bản K8s mới) | v1.37 |
| Lệ phí | 445 USD (gồm 1 lần thi lại + 2 lần Killer.sh) | 445 USD (gồm 1 lần thi lại + 2 lần Killer.sh) |
| Điều kiện | Không | **Phải đỗ CKA trước** |
| Hiệu lực | 2 năm | 2 năm |

Chi tiết: [docs/gioi-thieu.md](docs/gioi-thieu.md)

## Lộ trình tổng thể (~14–16 tuần)

```
Tuần 0      Chuẩn bị: Linux, container, YAML, dựng lab
Tuần 1–8    CKA  (8 tuần, ~10–12 giờ/tuần) → thi CKA
Tuần 9      Nghỉ / ôn lại / chờ kết quả
Tuần 10–15  CKS  (6 tuần, ~10–12 giờ/tuần) → thi CKS
```

| File | Nội dung |
|---|---|
| [docs/gioi-thieu.md](docs/gioi-thieu.md) | Giới thiệu CKA và CKS: format, domain, tỉ trọng, chi phí |
| [docs/tuan-0-chuan-bi.md](docs/tuan-0-chuan-bi.md) | Kiến thức nền cần có trước khi bắt đầu |
| [cka/lo-trinh-cka.md](cka/lo-trinh-cka.md) | Lộ trình CKA 8 tuần, chi tiết từng tuần |
| [cks/lo-trinh-cks.md](cks/lo-trinh-cks.md) | Lộ trình CKS 6 tuần, chi tiết từng tuần |
| [cka/notes/](cka/notes/README.md) | **Tài liệu học CKA** theo từng domain: giải thích, lệnh, YAML, bài tập |
| [cks/notes/](cks/notes/README.md) | **Tài liệu học CKS** theo từng domain: giải thích, lệnh, YAML, bài tập |
| [labs/README.md](labs/README.md) | Dựng môi trường lab và danh sách bài tập thực hành |
| [docs/tai-nguyen.md](docs/tai-nguyen.md) | Khóa học, sách, trang luyện đề, repo tham khảo |
| [docs/meo-thi.md](docs/meo-thi.md) | Mẹo làm bài, cấu hình terminal, checklist ngày thi |

## Theo dõi tiến độ

- [ ] Tuần 0 – Chuẩn bị nền tảng
- [ ] CKA tuần 1 – Kiến trúc cluster, kubeadm
- [ ] CKA tuần 2 – Vòng đời cluster, HA, etcd backup/restore
- [ ] CKA tuần 3 – RBAC, Helm, Kustomize, CRD/Operator
- [ ] CKA tuần 4 – Workloads & Scheduling
- [ ] CKA tuần 5 – Services & Networking, Gateway API
- [ ] CKA tuần 6 – Storage
- [ ] CKA tuần 7 – Troubleshooting
- [ ] CKA tuần 8 – Thi thử Killer.sh, ôn tập → **Thi CKA**
- [ ] CKS tuần 1 – Cluster Setup
- [ ] CKS tuần 2 – Cluster Hardening
- [ ] CKS tuần 3 – System Hardening
- [ ] CKS tuần 4 – Minimize Microservice Vulnerabilities
- [ ] CKS tuần 5 – Supply Chain Security, Runtime Security
- [ ] CKS tuần 6 – Thi thử Killer.sh, ôn tập → **Thi CKS**

## Nguồn chính thức

- CKA: https://training.linuxfoundation.org/certification/certified-kubernetes-administrator-cka/
- CKS: https://training.linuxfoundation.org/certification/certified-kubernetes-security-specialist/
- Curriculum: https://github.com/cncf/curriculum
- Tài liệu Kubernetes: https://kubernetes.io/docs/
