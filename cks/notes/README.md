# Tài liệu học CKS

Ghi chú kiến thức theo **curriculum CKS v1.37** (kiểm tra tại [cncf/curriculum](https://github.com/cncf/curriculum) tháng 12/2026). Học sau khi đã đỗ CKA và nắm chắc [tài liệu CKA](../../cka/notes/README.md). Mỗi bài có: giải thích, lệnh, YAML mẫu, bài tập thực hành và gợi ý đáp án, và link tài liệu chính thức.

| Bài | Domain (tỉ trọng) | Tuần trong [lộ trình](../lo-trinh-cks.md) |
|---|---|---|
| [01 – Cluster Setup](01-cluster-setup.md) | Cluster Setup (15%) | 1 |
| [02 – Cluster Hardening](02-cluster-hardening.md) | Cluster Hardening (15%) | 2 |
| [03 – System Hardening](03-system-hardening.md) | System Hardening (10%) | 3 |
| [04 – Minimize Microservice Vulnerabilities](04-microservice-vulnerabilities.md) | Minimize Microservice Vulnerabilities (20%) | 4 |
| [05 – Supply Chain Security](05-supply-chain-security.md) | Supply Chain Security (20%) | 5 |
| [06 – Monitoring, Logging & Runtime Security](06-monitoring-logging-runtime.md) | Monitoring, Logging and Runtime Security (20%) | 5 |

## Đối chiếu với curriculum

| Năng lực trong curriculum | Bài |
|---|---|
| Use Network security policies to restrict cluster level access | 01 |
| Use CIS benchmark to review the security configuration of Kubernetes components | 01 |
| Properly set up Ingress objects with TLS | 01 |
| Protect node metadata and endpoints | 01 |
| Verify platform binaries before deploying | 01 |
| Use Role Based Access Controls to minimize exposure | 02 |
| Exercise caution in using service accounts | 02 |
| Restrict access to Kubernetes API | 02 |
| Upgrade Kubernetes to avoid vulnerabilities | 02 |
| Minimize host OS footprint (reduce attack surface) | 03 |
| Using least-privilege identity and access management | 03 |
| Minimize external access to the network | 03 |
| Appropriately use kernel hardening tools such as AppArmor, seccomp | 03 |
| Use appropriate pod security standards | 04 |
| Manage Kubernetes secrets | 04 |
| Understand and implement isolation techniques (multi-tenancy, sandboxed containers) | 04 |
| Implement Pod-to-Pod encryption (Cilium, Istio) | 04 |
| Minimize base image footprint | 05 |
| Understand your supply chain (SBOM, CI/CD, artifact repositories) | 05 |
| Secure your supply chain (permitted registries, sign and validate artifacts) | 05 |
| Perform static analysis of user workloads and container images (Kubesec, KubeLinter) | 05 |
| Perform behavioral analytics to detect malicious activities | 06 |
| Detect threats within physical infrastructure, apps, networks, data, users and workloads | 06 |
| Investigate and identify phases of attack and bad actors within the environment | 06 |
| Ensure immutability of containers at runtime | 06 |
| Use Kubernetes audit logs to monitor access | 06 |

## Thao tác lặp lại nhiều nhất trong đề CKS

Sửa manifest static pod của apiserver xuất hiện ở bài 01, 02, 04, 05, 06. Luyện quy trình này đến mức không cần nghĩ:

```bash
cp /etc/kubernetes/manifests/kube-apiserver.yaml /root/kube-apiserver.yaml.bak   # backup NGOÀI thư mục manifests
vim /etc/kubernetes/manifests/kube-apiserver.yaml     # thêm flag + volumeMounts + volumes
watch crictl ps                                       # đợi apiserver lên lại
# Không lên? Xem lỗi:
crictl ps -a | grep apiserver; crictl logs <id>
tail /var/log/pods/kube-system_kube-apiserver-*/kube-apiserver/*.log
journalctl -u kubelet | tail                          # lỗi YAML
```

## Cách học mỗi bài

1. Đọc phần giải thích một lượt.
2. Gõ lại mọi lệnh và YAML trên cluster lab đã cài đủ công cụ CKS (xem [labs/README.md](../../labs/README.md)).
3. Làm bài tập **không nhìn** gợi ý, bấm giờ.
4. Lưu YAML, profile AppArmor/seccomp, rule Falco, audit policy vào `labs/cks/` để ôn.
