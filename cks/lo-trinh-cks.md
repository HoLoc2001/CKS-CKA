# Lộ trình CKS – 6 tuần

**Điều kiện:** đã đỗ CKA. Nên bắt đầu ngay sau CKA khi tay còn quen kubectl.

Giả định học **10–12 giờ/tuần**. CKS có nhiều công cụ bên ngoài Kubernetes (kube-bench, Trivy, Falco, AppArmor…), nên cần dựng đủ các công cụ đó trong lab.

Tài liệu học chi tiết theo domain: [notes/](notes/README.md).

Tỉ trọng domain: Cluster Setup 15% · Cluster Hardening 15% · System Hardening 10% · Minimize Microservice Vulnerabilities 20% · Supply Chain Security 20% · Monitoring, Logging & Runtime Security 20%.

---

## Tuần 1 – Cluster Setup (15%)

📘 **Tài liệu học:** [01-cluster-setup.md](notes/01-cluster-setup.md)

Học:
- NetworkPolicy ở mức bảo mật: default deny ingress + egress, chặn truy cập metadata cloud (`169.254.169.254`).
- **CIS Benchmark** với **kube-bench**: đọc báo cáo, sửa flag trong manifest apiserver/kubelet/etcd.
- Ingress với TLS: tạo Secret TLS, gắn vào Ingress.
- Bảo vệ node metadata và endpoint (kubelet port 10250, tắt anonymous auth).
- Kiểm tra **checksum (sha512)** của binary kubelet/kubectl trước khi dùng.

Lab:
- [ ] Chạy kube-bench, sửa ít nhất 5 mục FAIL.
- [ ] NetworkPolicy chặn pod truy cập `169.254.169.254`.
- [ ] Ingress HTTPS với chứng chỉ tự ký.
- [ ] So sánh `sha512sum` binary với file release chính thức.

## Tuần 2 – Cluster Hardening (15%)

📘 **Tài liệu học:** [02-cluster-hardening.md](notes/02-cluster-hardening.md)

Học:
- RBAC theo nguyên tắc tối thiểu quyền, tìm quyền thừa (`kubectl auth can-i --list --as`).
- ServiceAccount: `automountServiceAccountToken: false`, không dùng SA `default`, token ngắn hạn.
- Hạn chế truy cập API: tắt anonymous, `--authorization-mode=Node,RBAC`, không mở insecure port, giới hạn NodePort của apiserver.
- Admission controller: `--enable-admission-plugins` (NodeRestriction…).
- Nâng cấp Kubernetes để vá lỗ hổng (ôn lại kubeadm upgrade).

Lab:
- [ ] Tạo SA chỉ đọc secret trong một namespace, tắt automount trên pod khác.
- [ ] Sửa apiserver: tắt `--anonymous-auth`, bật NodeRestriction.
- [ ] Upgrade cluster thêm một minor version.

## Tuần 3 – System Hardening (10%)

📘 **Tài liệu học:** [03-system-hardening.md](notes/03-system-hardening.md)

Học:
- Giảm bề mặt tấn công của host: gỡ package/service không dùng, đóng port (`ss -tlnp`, `systemctl disable`).
- IAM tối thiểu quyền trên node, user Linux.
- Hạn chế mạng ra ngoài (firewall, egress NetworkPolicy).
- **AppArmor**: load profile (`apparmor_parser`), gán vào pod qua `securityContext.appArmorProfile`.
- **seccomp**: `RuntimeDefault`, profile tùy chỉnh trong `/var/lib/kubelet/seccomp/`, `securityContext.seccompProfile`.

Lab:
- [ ] Load một profile AppArmor chặn ghi file và gán vào pod.
- [ ] Pod dùng seccomp `RuntimeDefault` và một profile Localhost.
- [ ] Tìm và tắt một service đang lắng nghe không cần thiết trên node.

## Tuần 4 – Minimize Microservice Vulnerabilities (20%)

📘 **Tài liệu học:** [04-microservice-vulnerabilities.md](notes/04-microservice-vulnerabilities.md)

Học:
- **Pod Security Standards** (privileged / baseline / restricted) với **Pod Security Admission** qua label namespace (`enforce`, `audit`, `warn`).
- SecurityContext: `runAsNonRoot`, `runAsUser`, `allowPrivilegeEscalation: false`, `capabilities.drop: ["ALL"]`, `readOnlyRootFilesystem`.
- Quản lý Secret: **mã hóa Secret trong etcd** bằng `EncryptionConfiguration`, đọc secret thô từ etcd để kiểm tra.
- Cô lập: multi-tenancy theo namespace, **RuntimeClass** với gVisor (`runsc`) hoặc Kata.
- Mã hóa pod-to-pod: mTLS với Istio, hoặc mã hóa WireGuard/IPsec của Cilium.

Lab:
- [ ] Gắn label `pod-security.kubernetes.io/enforce=restricted` và sửa pod cho chạy được.
- [ ] Bật encryption at rest cho Secret, re-encrypt toàn bộ secret cũ.
- [ ] Tạo RuntimeClass gVisor và chạy pod với nó.
- [ ] Bật mTLS STRICT trong Istio (hoặc encryption trong Cilium).

## Tuần 5 – Supply Chain Security (20%) và Runtime Security (20%)

📘 **Tài liệu học:** [05-supply-chain-security.md](notes/05-supply-chain-security.md), [06-monitoring-logging-runtime.md](notes/06-monitoring-logging-runtime.md)

Tuần nặng nhất, có thể kéo dài thành 2 tuần nếu cần.

### Supply Chain Security
- Giảm base image: multi-stage build, distroless/alpine, không chạy root, pin tag/digest.
- SBOM (ví dụ `trivy image --format cyclonedx`, `syft`), CI/CD, artifact repository.
- Chỉ cho phép registry tin cậy: ImagePolicyWebhook, ValidatingAdmissionPolicy, hoặc OPA Gatekeeper / Kyverno.
- Ký và xác minh image (cosign).
- Phân tích tĩnh: **Kubesec**, **KubeLinter**; quét lỗ hổng image với **Trivy**.

### Monitoring, Logging & Runtime Security
- **Falco**: đọc rule, sửa output, tìm container vi phạm, viết rule đơn giản.
- Điều tra tấn công: tìm process lạ (`crictl`, `/proc`), xóa pod vi phạm.
- Container bất biến: `readOnlyRootFilesystem`, không shell, emptyDir cho chỗ cần ghi.
- **Audit log**: viết audit `Policy` (levels None/Metadata/Request/RequestResponse), bật trên apiserver (`--audit-policy-file`, `--audit-log-path`, mount volume).

Lab:
- [ ] Quét 3 image bằng Trivy, xóa pod dùng image có lỗ hổng CRITICAL.
- [ ] Viết Dockerfile tối giản, sửa các vấn đề Kubesec/KubeLinter báo.
- [ ] Chỉ cho phép image từ một registry bằng ValidatingAdmissionPolicy hoặc Kyverno/Gatekeeper.
- [ ] Ký và verify image bằng cosign.
- [ ] Cài Falco, sửa rule để log ra format yêu cầu, tìm pod đang mở shell.
- [ ] Bật audit log, ghi metadata cho secret và RequestResponse cho một namespace.

## Tuần 6 – Thi thử và ôn tập

- [ ] **Killer.sh CKS phiên 1**, đọc kỹ lời giải.
- [ ] Ôn các phần hay sai: audit log, encryption, AppArmor, Falco, sửa manifest apiserver.
- [ ] **Killer.sh CKS phiên 2**.
- [ ] Luyện thao tác sửa `kube-apiserver.yaml` và chờ apiserver khởi động lại thật nhanh (đề CKS sửa apiserver rất nhiều).
- [ ] Đặt lịch thi.

## Bảng tự đánh giá trước khi thi

| Kỹ năng | Tự tin? |
|---|---|
| kube-bench + sửa flag | ☐ |
| NetworkPolicy chặn metadata | ☐ |
| RBAC/SA tối thiểu quyền | ☐ |
| AppArmor, seccomp | ☐ |
| Pod Security Admission, securityContext | ☐ |
| Encryption at rest | ☐ |
| RuntimeClass gVisor | ☐ |
| Trivy, Kubesec, KubeLinter | ☐ |
| Admission policy giới hạn registry | ☐ |
| Falco | ☐ |
| Audit policy | ☐ |
