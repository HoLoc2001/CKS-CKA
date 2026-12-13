# Tuần 0 – Chuẩn bị nền tảng

Nếu bạn đã dùng Linux và Docker hằng ngày, có thể lướt nhanh tuần này trong 2–3 buổi.

## Mục tiêu

- Thao tác Linux thành thạo trên terminal.
- Hiểu container là gì, image là gì.
- Viết và đọc YAML không lỗi.
- Có sẵn một môi trường lab để học suốt lộ trình.

## Nội dung

### Linux
- Điều hướng, quyền file (`chmod`, `chown`), user/group.
- `systemctl`, `journalctl -u kubelet` (rất hay dùng khi troubleshoot).
- Mạng cơ bản: `ip a`, `ss -tlnp`, `curl`, `nslookup`/`dig`, `/etc/hosts`.
- Xử lý text: `grep`, `awk`, `sed`, `less`, `tail -f`.
- Trình soạn thảo **vim** (hoặc nano): sửa YAML nhanh, `:set paste`, indent bằng dấu cách.

### Container
- Docker / containerd: build, run, image layer, registry.
- `crictl` (dùng thay docker trên node Kubernetes): `crictl ps`, `crictl logs`, `crictl images`.

### YAML và Kubernetes cơ bản
- Cú pháp YAML: map, list, multi-document `---`.
- Khái niệm: Pod, Deployment, Service, Namespace, ConfigMap, Secret.
- Đọc qua [Kubernetes Concepts](https://kubernetes.io/docs/concepts/).

## Bài tập

1. Dựng lab theo [labs/README.md](../labs/README.md).
2. Chạy một pod nginx, expose bằng Service, curl được từ pod khác.
3. Tập dùng `kubectl explain pod.spec.containers --recursive | less`.
4. Bookmark và làm quen cấu trúc `kubernetes.io/docs` (trong phòng thi chỉ có trang này).

## Tự kiểm tra

- [ ] Tạo được pod, deployment, service bằng lệnh imperative (`kubectl run`, `kubectl create`, `kubectl expose`).
- [ ] Sinh YAML bằng `--dry-run=client -o yaml` rồi sửa bằng vim.
- [ ] Xem được log kubelet bằng `journalctl`.
