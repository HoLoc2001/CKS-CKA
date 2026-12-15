# Lộ trình CKA – 8 tuần

Giả định học khoảng **10–12 giờ/tuần** (1,5 giờ mỗi tối + buổi dài cuối tuần). Mỗi tuần gồm: học lý thuyết, làm lab, và tự kiểm tra. Quy tắc vàng: **70% thời gian là gõ lệnh**, không chỉ đọc.

Tài liệu học chi tiết theo domain: [notes/](notes/README.md).

Tỉ trọng domain (curriculum v1.37): Troubleshooting 30% · Cluster Architecture 25% · Services & Networking 20% · Workloads & Scheduling 15% · Storage 10%.

---

## Tuần 1 – Kiến trúc cluster và kubeadm

📘 **Tài liệu học:** [01-kien-truc-cluster.md](notes/01-kien-truc-cluster.md)

**Domain:** Cluster Architecture, Installation & Configuration

Học:
- Thành phần control plane: kube-apiserver, etcd, kube-scheduler, kube-controller-manager; trên node: kubelet, kube-proxy, container runtime.
- Static pod tại `/etc/kubernetes/manifests`.
- Extension interfaces: **CRI** (containerd), **CNI** (Calico, Cilium, Flannel), **CSI**.
- Chuẩn bị hạ tầng: tắt swap, bật `br_netfilter`, `ip_forward`, cài containerd, kubeadm, kubelet, kubectl.

Lab:
- [ ] Dựng cluster 1 control plane + 1–2 worker bằng `kubeadm init` / `kubeadm join`.
- [ ] Cài CNI và kiểm tra node `Ready`.
- [ ] Tạo lại join token: `kubeadm token create --print-join-command`.
- [ ] Tìm hiểu file `/etc/kubernetes/*.conf` và kubeconfig, chuyển context.

Tài liệu: [Creating a cluster with kubeadm](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/create-cluster-kubeadm/)

## Tuần 2 – Vòng đời cluster, HA, etcd

📘 **Tài liệu học:** [01-kien-truc-cluster.md](notes/01-kien-truc-cluster.md)

**Domain:** Cluster Architecture, Installation & Configuration

Học:
- Nâng cấp cluster bằng kubeadm (control plane trước, worker sau; `drain` → upgrade → `uncordon`).
- Control plane HA: stacked etcd vs external etcd, load balancer phía trước apiserver.
- Backup và restore etcd bằng `etcdctl snapshot save/restore` (nhớ cert, endpoint).
- Quản lý certificate: `kubeadm certs check-expiration`, `kubeadm certs renew`.

Lab:
- [ ] Upgrade cluster lên một minor version mới.
- [ ] Backup etcd, xóa vài resource, restore và kiểm tra lại.
- [ ] `kubectl drain` / `cordon` / `uncordon` một node.

Tài liệu: [Upgrading kubeadm clusters](https://kubernetes.io/docs/tasks/administer-cluster/kubeadm/kubeadm-upgrade/), [Operating etcd](https://kubernetes.io/docs/tasks/administer-cluster/configure-upgrade-etcd/)

## Tuần 3 – RBAC, Helm, Kustomize, CRD/Operator

📘 **Tài liệu học:** [02-rbac-helm-kustomize-crd.md](notes/02-rbac-helm-kustomize-crd.md)

**Domain:** Cluster Architecture, Installation & Configuration

Học:
- RBAC: Role, ClusterRole, RoleBinding, ClusterRoleBinding, ServiceAccount; `kubectl auth can-i --as`.
- Tạo user bằng CSR (CertificateSigningRequest) và thêm vào kubeconfig.
- **Helm**: `repo add`, `install`, `upgrade`, `rollback`, `--set`, `-f values.yaml`, `helm template`.
- **Kustomize**: `kubectl apply -k`, base/overlay, patches.
- **CRD và Operator**: cài CRD, tạo custom resource, cài một operator (ví dụ cert-manager) bằng Helm.

Lab:
- [ ] Tạo user `dev` chỉ được `get/list pods` trong namespace `dev`.
- [ ] ServiceAccount có quyền đọc deployments ở mọi namespace.
- [ ] Cài một chart bằng Helm với values tùy chỉnh, rồi rollback.
- [ ] Viết overlay Kustomize đổi replicas và image tag.
- [ ] Liệt kê CRD, tạo một custom resource.

## Tuần 4 – Workloads & Scheduling

📘 **Tài liệu học:** [03-workloads-scheduling.md](notes/03-workloads-scheduling.md)

**Domain:** Workloads & Scheduling (15%)

Học:
- Deployment: rolling update, `maxSurge`/`maxUnavailable`, `kubectl rollout status/history/undo`.
- ConfigMap, Secret: env, envFrom, mount volume.
- Self-healing: ReplicaSet, liveness/readiness/startup probe, DaemonSet, StatefulSet, Job, CronJob.
- Autoscaling: HPA (cần metrics-server), khái niệm VPA.
- Scheduling: requests/limits, LimitRange, ResourceQuota, nodeSelector, node affinity, pod affinity/anti-affinity, taints & tolerations, PriorityClass.

Lab:
- [ ] Update image cho deployment, rollback về revision cũ.
- [ ] Mount ConfigMap thành file và Secret thành env.
- [ ] Tạo HPA theo CPU, sinh tải để thấy scale.
- [ ] Ép pod chạy trên một node bằng affinity; taint node và tạo pod có toleration.
- [ ] Sidecar container / init container.

## Tuần 5 – Services & Networking

📘 **Tài liệu học:** [04-services-networking.md](notes/04-services-networking.md)

**Domain:** Services & Networking (20%)

Học:
- Mô hình mạng Kubernetes, kết nối Pod-to-Pod, vai trò CNI và kube-proxy.
- Service: ClusterIP, NodePort, LoadBalancer, headless; Endpoints/EndpointSlice.
- **NetworkPolicy**: ingress/egress, podSelector, namespaceSelector, default deny.
- Ingress controller (ví dụ ingress-nginx) và Ingress resource (path, host, TLS).
- **Gateway API**: GatewayClass, Gateway, HTTPRoute (đây là phần mới, rất nên luyện).
- **CoreDNS**: tên DNS của service/pod, ConfigMap `coredns`.

Lab:
- [ ] Default deny toàn namespace, rồi chỉ cho frontend gọi backend cổng 8080.
- [ ] Expose app bằng NodePort và Ingress có 2 path.
- [ ] Cài một Gateway API implementation, tạo Gateway + HTTPRoute chia traffic.
- [ ] `nslookup my-svc.my-ns.svc.cluster.local` từ pod busybox.

## Tuần 6 – Storage

📘 **Tài liệu học:** [05-storage.md](notes/05-storage.md)

**Domain:** Storage (10%)

Học:
- Volume: emptyDir, hostPath, configMap, secret, projected.
- PersistentVolume, PersistentVolumeClaim, binding.
- Access modes (RWO, ROX, RWX, RWOP), reclaim policy (Retain, Delete), volumeMode.
- StorageClass, dynamic provisioning, `volumeBindingMode: WaitForFirstConsumer`, mở rộng volume.

Lab:
- [ ] Tạo PV hostPath + PVC + pod mount và ghi dữ liệu.
- [ ] Cài local-path-provisioner, tạo PVC động.
- [ ] Đặt StorageClass mặc định.

Tuần này nhẹ, dùng thời gian còn lại để **ôn tuần 1–5**.

## Tuần 7 – Troubleshooting

📘 **Tài liệu học:** [06-troubleshooting.md](notes/06-troubleshooting.md)

**Domain:** Troubleshooting (30%) – domain nặng điểm nhất

Học:
- Quy trình: `kubectl get` → `describe` → `logs` (`--previous`) → `events` → vào node.
- Node `NotReady`: kubelet chết, sai config, hết disk, container runtime lỗi → `systemctl status kubelet`, `journalctl -u kubelet`.
- Control plane hỏng: sửa static pod manifest (sai flag, sai đường dẫn cert), `crictl ps -a`, `crictl logs`.
- App lỗi: CrashLoopBackOff, ImagePullBackOff, Pending (thiếu tài nguyên, taint, PVC chưa bind).
- Network: Service không có endpoint (sai selector), sai port/targetPort, DNS lỗi, NetworkPolicy chặn.
- Theo dõi tài nguyên: `kubectl top node/pod` (metrics-server).

Lab (tự phá rồi tự sửa):
- [ ] Sửa sai tên image trong `kube-scheduler.yaml` rồi khắc phục.
- [ ] Stop kubelet trên worker, tìm nguyên nhân node NotReady.
- [ ] Service đổi selector sai, tìm ra vì sao không có endpoint.
- [ ] Scale coredns về 0, debug DNS.
- [ ] Đọc log container đã chết bằng `crictl` và `kubectl logs --previous`.

## Tuần 8 – Thi thử và ôn tập

- [ ] **Killer.sh phiên 1** đầu tuần. Đừng lo nếu điểm thấp, đề này khó hơn đề thật. Đọc kỹ lời giải.
- [ ] Ôn lại phần yếu, làm lại các bài sai.
- [ ] **Killer.sh phiên 2** cuối tuần (có thể làm lại cùng bộ đề để luyện tốc độ).
- [ ] Đọc [meo-thi.md](../docs/meo-thi.md), kiểm tra máy theo yêu cầu PSI.
- [ ] Đặt lịch thi khi làm Killer.sh đạt ~70%+ trong thời gian cho phép.

## Bảng tự đánh giá trước khi thi

| Kỹ năng | Tự tin? |
|---|---|
| kubeadm init/join/upgrade | ☐ |
| etcd backup/restore | ☐ |
| RBAC + CSR user | ☐ |
| Helm, Kustomize | ☐ |
| Deployment rollout/rollback, HPA | ☐ |
| Affinity, taint/toleration | ☐ |
| NetworkPolicy | ☐ |
| Ingress, Gateway API | ☐ |
| PV/PVC/StorageClass | ☐ |
| Sửa node NotReady, control plane hỏng | ☐ |
