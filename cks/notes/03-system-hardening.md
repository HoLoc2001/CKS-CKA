# CKS 03 – System Hardening

**Domain:** System Hardening (10%) · **Lộ trình:** [Tuần 3](../lo-trinh-cks.md)

Mục tiêu sau bài này:
- Thu nhỏ bề mặt tấn công của OS trên node.
- Áp dụng tối thiểu quyền cho user, file, IAM.
- Hạn chế truy cập mạng từ bên ngoài vào node.
- Dùng AppArmor và seccomp cho container.

---

## 1. Giảm bề mặt tấn công của host

Nguyên tắc: node chỉ nên chạy đúng những gì Kubernetes cần.

```bash
# Service đang chạy
systemctl list-units --type=service --state=running
systemctl list-unit-files --state=enabled

# Cổng đang lắng nghe và process tương ứng
ss -tlnp
ss -ulnp
lsof -i :21                         # tìm process mở cổng 21

# Tắt và gỡ thứ không cần
systemctl stop vsftpd && systemctl disable vsftpd
apt list --installed | grep -E 'ftp|telnet|snmp'
apt-get purge -y vsftpd

# Kernel module không cần
lsmod
echo "blacklist dccp" >> /etc/modprobe.d/blacklist.conf
```

Dạng câu hỏi thường gặp: "Có một service đang lắng nghe cổng X, hãy tìm và tắt nó (và xóa binary/package)."

```bash
ss -tlnp | grep :8888                # users:(("app",pid=1234,...))
ls -l /proc/1234/exe                 # đường dẫn binary
systemctl status 1234                # unit nào khởi chạy process này
```

Hệ điều hành tối giản cho node: Flatcar, Bottlerocket, Talos, hoặc image Ubuntu minimal.

## 2. Tối thiểu quyền: user, file, IAM

```bash
# User có shell đăng nhập, user có UID 0
grep -v -E 'nologin|false' /etc/passwd
awk -F: '$3==0' /etc/passwd

# Ai có sudo
getent group sudo
cat /etc/sudoers; ls /etc/sudoers.d/

# Khóa/xóa user không cần
usermod -s /usr/sbin/nologin olduser
userdel -r olduser

# Quyền file nhạy cảm
chmod 600 /etc/kubernetes/admin.conf
chmod 600 /etc/kubernetes/pki/*.key
find / -perm -4000 -type f 2>/dev/null      # file SUID
```

SSH: tắt đăng nhập root (`PermitRootLogin no`), chỉ dùng key (`PasswordAuthentication no`) trong `/etc/ssh/sshd_config`, rồi `systemctl restart ssh`.

IAM trên cloud: role gắn với node chỉ cấp quyền cần cho kubelet/CNI/CSI; pod dùng identity riêng (IRSA trên EKS, Workload Identity trên GKE), không dùng credential của node.

## 3. Hạn chế truy cập mạng vào node

- Chỉ mở cổng cần thiết (xem bảng cổng ở [bài 01](01-cluster-setup.md#4-bảo-vệ-node-metadata-và-endpoint)).
- Dùng firewall trên host hoặc security group:

```bash
ufw default deny incoming
ufw allow 22/tcp
ufw allow 6443/tcp                          # chỉ trên control plane
ufw allow from 10.0.0.0/24 to any port 10250 proto tcp
ufw enable
ufw status numbered
```

- Ở mức pod: NetworkPolicy egress để pod không gọi tùy ý ra Internet.

## 4. AppArmor

AppArmor là LSM (Linux Security Module) giới hạn những gì một chương trình được làm (đọc/ghi file nào, dùng network, capability…). Profile có 2 mode: **enforce** (chặn) và **complain** (chỉ ghi log).

```bash
aa-status                                   # profile đã nạp, mode, process đang dùng
cat /sys/module/apparmor/parameters/enabled # Y
apparmor_parser -q /etc/apparmor.d/k8s-deny-write      # nạp profile (phải nạp trên NODE mà pod chạy)
apparmor_parser -r /etc/apparmor.d/k8s-deny-write      # nạp lại sau khi sửa
aa-status | grep k8s-deny-write
```

Profile ví dụ: chặn ghi file.

```
#include <tunables/global>

profile k8s-deny-write flags=(attach_disconnected) {
  #include <abstractions/base>

  file,
  # Chặn mọi thao tác ghi
  deny /** w,
}
```

Gán profile cho container bằng trường `appArmorProfile` (GA từ v1.30, thay cho annotation cũ `container.apparmor.security.beta.kubernetes.io/<container>`):

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: hello-apparmor
spec:
  nodeName: worker1                 # node đã nạp profile
  securityContext:
    appArmorProfile:                # mức pod
      type: RuntimeDefault
  containers:
  - name: hello
    image: busybox
    command: ["sh", "-c", "echo hi && sleep 3600"]
    securityContext:
      appArmorProfile:              # mức container ghi đè mức pod
        type: Localhost
        localhostProfile: k8s-deny-write    # TÊN profile (dòng "profile <tên>"), không phải tên file
```

`type`: `RuntimeDefault` (profile mặc định của containerd), `Localhost` (profile đã nạp trên node), `Unconfined`.

```bash
kubectl exec hello-apparmor -- touch /tmp/x                  # Permission denied
kubectl exec hello-apparmor -- cat /proc/1/attr/current      # k8s-deny-write (enforce)
```

Nếu profile chưa được nạp trên node, pod sẽ không khởi động được và báo lỗi trong `describe`.

## 5. seccomp

seccomp lọc **system call** mà process được phép gọi.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: seccomp-default
spec:
  securityContext:
    seccompProfile:
      type: RuntimeDefault          # profile mặc định của runtime, chặn ~40+ syscall nguy hiểm
  containers:
  - name: app
    image: nginx
```

Profile tùy chỉnh đặt trong thư mục seccomp của kubelet (mặc định `/var/lib/kubelet/seccomp/`), đường dẫn khai báo **tương đối** với thư mục đó:

```jsonc
// /var/lib/kubelet/seccomp/profiles/audit.json – chỉ ghi log mọi syscall
{
  "defaultAction": "SCMP_ACT_LOG"
}
```

```jsonc
// /var/lib/kubelet/seccomp/profiles/deny-chmod.json – cho phép tất cả trừ chmod
{
  "defaultAction": "SCMP_ACT_ALLOW",
  "syscalls": [
    { "names": ["chmod", "fchmod", "fchmodat", "fchmodat2"], "action": "SCMP_ACT_ERRNO" }
  ]
}
```

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: seccomp-custom
spec:
  containers:
  - name: app
    image: busybox
    command: ["sh", "-c", "sleep 3600"]
    securityContext:
      seccompProfile:
        type: Localhost
        localhostProfile: profiles/deny-chmod.json
```

```bash
kubectl exec seccomp-custom -- chmod 777 /tmp      # Operation not permitted
kubectl exec seccomp-custom -- grep Seccomp /proc/1/status    # Seccomp: 2 (filter mode)
```

Action hay gặp: `SCMP_ACT_ALLOW`, `SCMP_ACT_ERRNO` (từ chối, trả lỗi), `SCMP_ACT_LOG` (cho phép nhưng ghi log), `SCMP_ACT_KILL`.

Bật seccomp `RuntimeDefault` cho mọi pod trên node mà không sửa manifest: trong `/var/lib/kubelet/config.yaml` đặt `seccompDefault: true` rồi restart kubelet.

Log syscall bị chặn/ghi nhận xem ở `/var/log/syslog` hoặc `journalctl -k | grep -i audit`.

---

## Bài tập thực hành

1. Trên worker1 có một process lắng nghe cổng lạ. Tìm, dừng service, gỡ package và xóa binary.
2. Liệt kê user có UID 0 và user có shell đăng nhập. Khóa user `test`.
3. Viết profile AppArmor `k8s-no-net` chặn mọi network (`deny network,`), nạp vào worker1 và gán cho pod `curl`. Chứng minh pod không gọi mạng được.
4. Tạo deployment `secure` có seccomp `RuntimeDefault` ở mức pod.
5. Viết seccomp profile chặn `mkdir`, gán cho pod và kiểm tra.
6. Bật `seccompDefault` trên kubelet của một node và kiểm tra pod mới tạo có `Seccomp: 2`.

<details>
<summary>Gợi ý đáp án</summary>

1. `ss -tlnp`, `systemctl status <pid>`, `systemctl disable --now <svc>`, `apt purge`, `rm` binary từ `/proc/<pid>/exe`.
2. `awk -F: '$3==0' /etc/passwd`; `usermod -L test` hoặc `usermod -s /usr/sbin/nologin test`.
3. Profile có `deny network,`; `apparmor_parser -q <file>` trên worker1; pod có `nodeName: worker1` và `appArmorProfile.type: Localhost`.
4. Mục 5, đặt ở `spec.template.spec.securityContext`.
5. `"names": ["mkdir", "mkdirat"], "action": "SCMP_ACT_ERRNO"`.
6. Mục 5.

</details>

## Tài liệu chính thức

- [Restrict a Container's Access to Resources with AppArmor](https://kubernetes.io/docs/tutorials/security/apparmor/)
- [Restrict a Container's Syscalls with seccomp](https://kubernetes.io/docs/tutorials/security/seccomp/)
- [Linux kernel security constraints for Pods and containers](https://kubernetes.io/docs/concepts/security/linux-kernel-security-constraints/)
- [Security Checklist](https://kubernetes.io/docs/concepts/security/security-checklist/)
