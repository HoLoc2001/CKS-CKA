# Mẹo thi CKA và CKS

## Chiến thuật làm bài

1. **Lướt toàn bộ đề trước**, làm câu dễ và nhiều điểm trước. Câu nào kẹt quá 5–7 phút thì đánh dấu (flag) và qua câu khác.
2. **Luôn chuyển context** bằng lệnh được cho ở đầu mỗi câu (`kubectl config use-context ...`). Làm đúng mà sai cluster là mất điểm. Một số câu yêu cầu `ssh` vào node, nhớ `exit` khi xong.
3. **Đọc kỹ namespace, tên resource, đường dẫn file output.** Đề thường yêu cầu lưu kết quả vào file cụ thể.
4. **Có điểm từng phần**: làm được một nửa vẫn hơn bỏ trống.
5. Sau mỗi câu, **kiểm tra lại** bằng `kubectl get/describe`.

## Tăng tốc với kubectl

```bash
alias k=kubectl                       # thường đã có sẵn
export do="--dry-run=client -o yaml"  # k run nginx --image=nginx $do > pod.yaml
export now="--force --grace-period 0" # k delete pod x $now
```

- Dùng lệnh imperative để sinh YAML rồi sửa, thay vì gõ từ đầu: `k create deploy`, `k expose`, `k create role`, `k create rolebinding`, `k create secret`, `k create configmap`, `k create ingress`, `k create cronjob`…
- `k explain <resource>.spec --recursive` khi quên tên trường.
- `k get pod -A -o wide`, `k get events -A --sort-by=.lastTimestamp`.
- `k auth can-i <verb> <resource> --as=<user> -n <ns>` để kiểm tra RBAC.

## Vim

```vim
" ~/.vimrc
set expandtab tabstop=2 shiftwidth=2
```

- Dán YAML từ tài liệu: `:set paste` trước khi dán để không bị lệch indent.
- Thụt khối: chọn bằng `V` rồi `>` hoặc `<`.

## Riêng CKA

- **etcd backup/restore** gần như chắc chắn có: thuộc vị trí cert (`/etc/kubernetes/pki/etcd/`) và cách sửa `--data-dir` trong `etcd.yaml` sau khi restore.
- Câu upgrade cluster: làm đúng thứ tự, `apt-mark unhold` → cài phiên bản → `kubeadm upgrade apply/node` → upgrade kubelet → `systemctl daemon-reload && systemctl restart kubelet`.
- Troubleshooting 30%: luyện đến mức phản xạ `systemctl status kubelet`, `journalctl -u kubelet`, `crictl ps -a`.

## Riêng CKS

- Rất nhiều câu **sửa `/etc/kubernetes/manifests/kube-apiserver.yaml`**. Luôn **backup trước khi sửa** (`cp ... /root/kube-apiserver.yaml.bak`, đừng để file backup trong thư mục manifests). Nếu apiserver không lên lại: `crictl ps -a | grep apiserver`, `crictl logs <id>`, hoặc xem `/var/log/pods/`.
- Nhớ thêm `volumes` và `volumeMounts` khi apiserver cần đọc file mới (audit policy, encryption config).
- Đề CKS dài hơn CKA so với thời gian: ưu tiên tốc độ.
- Biết dùng các công cụ được cài sẵn trên máy thi: `trivy`, `kube-bench`, `falco`, `apparmor_parser`.

## Checklist trước ngày thi

- [ ] Chạy kiểm tra hệ thống của PSI (compatibility check) trên đúng máy sẽ thi.
- [ ] Màn hình duy nhất (rút màn hình phụ), webcam, micro hoạt động.
- [ ] Phòng riêng, bàn trống hoàn toàn, không giấy tờ, không điện thoại trong tầm tay.
- [ ] Giấy tờ tùy thân có ảnh, tên khớp với tên đăng ký (hộ chiếu là an toàn nhất).
- [ ] Mạng ổn định, tắt VPN, đóng các ứng dụng khác.
- [ ] Vào phòng chờ sớm 15–30 phút để check-in.
- [ ] Ngủ đủ giấc. 2 giờ tập trung cao độ là khá mệt.

## Sau khi thi

- Kết quả qua email trong khoảng 24 giờ.
- Trượt thì dùng lượt thi lại miễn phí: xem lại domain yếu, làm lại Killer.sh rồi đặt lịch.
- Đỗ CKA → bắt đầu [lộ trình CKS](../cks/lo-trinh-cks.md) càng sớm càng tốt.
