# CKS 02 – Cluster Hardening

**Domain:** Cluster Hardening (15%) · **Lộ trình:** [Tuần 2](../lo-trinh-cks.md)

Mục tiêu sau bài này:
- Thu hẹp quyền RBAC theo nguyên tắc tối thiểu quyền, tìm quyền thừa.
- Dùng ServiceAccount an toàn: không dùng SA `default`, tắt automount, token ngắn hạn.
- Khóa truy cập Kubernetes API: anonymous, authorization mode, admission plugin, phơi apiserver ra ngoài.
- Nâng cấp Kubernetes để vá lỗ hổng.

---

## 1. RBAC tối thiểu quyền

Ôn cơ bản ở [CKA 02](../../cka/notes/02-rbac-helm-kustomize-crd.md#2-rbac). Ở CKS, đề thường cho sẵn quyền **quá rộng** và yêu cầu thu hẹp.

Những quyền nguy hiểm cần soi kỹ:

| Quyền | Vì sao nguy hiểm |
|---|---|
| `*` trên `*` | Tương đương cluster-admin |
| `get/list/watch secrets` | Đọc mọi secret, kể cả token SA khác |
| `create pods` | Tạo pod mount secret, hostPath, chạy privileged → leo thang |
| `pods/exec`, `pods/attach` | Vào container đang chạy |
| `escalate`, `bind` trên roles | Tự cấp quyền cao hơn |
| `impersonate` | Giả làm user khác |
| `create serviceaccounts/token` | Sinh token cho SA khác |
| `nodes/proxy` | Gọi thẳng kubelet API |

```bash
# Ai có quyền gì?
kubectl auth can-i --list --as=system:serviceaccount:dev:app -n dev
kubectl auth can-i get secrets -A --as=system:serviceaccount:dev:app

# Ai được gán cluster-admin?
kubectl get clusterrolebindings -o json | \
  jq -r '.items[] | select(.roleRef.name=="cluster-admin") | .metadata.name + " → " + ([.subjects[]?.name] | join(","))'

# Role nào đang dùng wildcard?
kubectl get roles,clusterroles -A -o yaml | grep -B8 "'\*'" | grep -E 'name:|\*'

kubectl describe rolebinding -n dev
kubectl edit role app-role -n dev                 # thu hẹp verbs/resources
```

Nguyên tắc:
- Dùng Role (namespace) thay vì ClusterRole khi có thể.
- Liệt kê cụ thể `verbs` và `resources`, tránh `*`.
- Dùng `resourceNames` để giới hạn vào object cụ thể.
- Không gán quyền trực tiếp cho user lẻ nếu có thể gán cho group.

## 2. ServiceAccount an toàn

Mỗi namespace có SA `default`, pod không khai báo SA sẽ dùng nó, và token được tự mount vào `/var/run/secrets/kubernetes.io/serviceaccount/token`.

```yaml
# Tắt automount ở mức SA
apiVersion: v1
kind: ServiceAccount
metadata:
  name: default
  namespace: prod
automountServiceAccountToken: false
---
# Tạo SA riêng cho app, không gán quyền nếu app không gọi API
apiVersion: v1
kind: ServiceAccount
metadata:
  name: web
  namespace: prod
automountServiceAccountToken: false
---
apiVersion: v1
kind: Pod
metadata:
  name: web
  namespace: prod
spec:
  serviceAccountName: web
  automountServiceAccountToken: false     # mức pod ghi đè mức SA
  containers:
  - name: web
    image: nginx
```

Kiểm tra:

```bash
kubectl exec -n prod web -- ls /var/run/secrets/kubernetes.io/serviceaccount   # phải báo không tồn tại
kubectl get pod web -n prod -o yaml | grep -i automount
```

Token:
- Từ v1.24 Kubernetes **không** tự tạo Secret token dài hạn cho SA nữa. Token mount vào pod là **projected token** có thời hạn, gắn với pod (bound token).
- Tạo token ngắn hạn: `kubectl create token web -n prod --duration=10m`.
- Tránh tạo Secret loại `kubernetes.io/service-account-token` (token không hết hạn). Tìm các secret loại này để dọn: `kubectl get secrets -A --field-selector type=kubernetes.io/service-account-token`.

Mount token thủ công với audience và thời hạn tùy chỉnh:

```yaml
  volumes:
  - name: token
    projected:
      sources:
      - serviceAccountToken:
          path: token
          expirationSeconds: 3600
          audience: vault
```

## 3. Hạn chế truy cập Kubernetes API

Các flag của `kube-apiserver` cần nắm:

| Flag | Giá trị an toàn | Ý nghĩa |
|---|---|---|
| `--anonymous-auth` | `false` | Không cho request không xác thực (lưu ý: kubeadm dùng anonymous cho health check; tắt đi thì cần chỉnh probe hoặc dùng `AuthenticationConfiguration` để chỉ cho anonymous ở `/livez`, `/readyz`, `/healthz`) |
| `--authorization-mode` | `Node,RBAC` | Không bao giờ có `AlwaysAllow` |
| `--enable-admission-plugins` | có `NodeRestriction` | Giới hạn kubelet |
| `--insecure-port` | (đã bị loại bỏ) | Nếu đề có, xóa đi |
| `--profiling` | `false` | |
| `--kubelet-certificate-authority` | đường dẫn CA | Apiserver xác minh cert kubelet |
| `--service-account-lookup` | `true` (mặc định) | Token của SA đã xóa bị từ chối |

Kiểm tra anonymous:

```bash
curl -k https://<cp-ip>:6443/api/v1/namespaces      # phải 401 (hoặc 403 nếu anonymous bật nhưng không có quyền)
kubectl get clusterrolebindings -o wide | grep -E 'system:anonymous|system:unauthenticated'
```

Một binding gán quyền cho `system:anonymous` hoặc group `system:unauthenticated` là lỗ hổng nghiêm trọng, xóa ngay.

Phơi apiserver ra ngoài:
- Service `kubernetes` trong namespace `default` phải là `ClusterIP`. Nếu đề đổi thành `NodePort`, đổi lại.
- Giới hạn IP truy cập 6443 bằng firewall/security group.

```bash
kubectl get svc kubernetes -n default
kubectl edit svc kubernetes -n default        # type: ClusterIP, xóa nodePort
```

Lưu ý: apiserver tự đồng bộ lại service `kubernetes`; nếu đề yêu cầu tắt NodePort, cũng kiểm tra flag `--kubernetes-service-node-port` trong manifest apiserver và xóa nếu có.

### Admission controllers

```bash
# Xem plugin đang bật
grep admission /etc/kubernetes/manifests/kube-apiserver.yaml
# Danh sách plugin bật mặc định: xem tài liệu Admission Controllers
```

Admission plugin quan trọng cho CKS: `NodeRestriction`, `PodSecurity` (mặc định bật), `ImagePolicyWebhook` ([bài 05](05-supply-chain-security.md)), `ValidatingAdmissionPolicy`/`ValidatingAdmissionWebhook`, `MutatingAdmissionWebhook`.

## 4. Nâng cấp Kubernetes để vá lỗ hổng

- Kubernetes hỗ trợ 3 minor version gần nhất (khoảng 14 tháng mỗi bản). Bản quá cũ không còn được vá CVE.
- Theo dõi [Kubernetes security announcements](https://kubernetes.io/docs/reference/issues-security/official-cve-feed/).
- Quy trình nâng cấp giống [CKA 01](../../cka/notes/01-kien-truc-cluster.md#6-nâng-cấp-cluster-kubeadm-upgrade). Đề CKS có thể yêu cầu nâng một node control plane và một worker lên đúng phiên bản của các node còn lại.

```bash
kubectl get nodes                      # so phiên bản
kubeadm upgrade plan
```

---

## Bài tập thực hành

1. SA `ci` trong namespace `build` đang có ClusterRole `edit` qua ClusterRoleBinding. Thu hẹp thành chỉ `create, get, list` deployments trong namespace `build`.
2. Tìm tất cả ClusterRoleBinding gán `cluster-admin` và tất cả binding liên quan đến `system:anonymous`.
3. Trong namespace `prod`, sửa SA `default` không tự mount token. Tạo SA `web` cho deployment `web`, không mount token.
4. Tạo token cho SA `monitor` có thời hạn 15 phút, dùng `curl` gọi API bằng token đó.
5. Tắt `--anonymous-auth` trên apiserver mà apiserver vẫn chạy được (xử lý probe). Sau đó bật lại theo hướng chỉ cho phép anonymous trên `/livez`, `/readyz`, `/healthz`.
6. Service `kubernetes` bị đổi sang NodePort. Đổi lại ClusterIP.
7. Đảm bảo apiserver dùng `Node,RBAC` và bật `NodeRestriction`.

<details>
<summary>Gợi ý đáp án</summary>

1. Xóa ClusterRoleBinding, tạo Role + RoleBinding trong `build`.
2. Dùng lệnh `jq` ở mục 1; `kubectl get clusterrolebindings,rolebindings -A -o wide | grep -i anonymous`.
3. `kubectl patch sa default -n prod -p '{"automountServiceAccountToken":false}'`.
4. `TOKEN=$(kubectl create token monitor --duration=15m)`; `curl -k -H "Authorization: Bearer $TOKEN" https://<cp>:6443/api/v1/namespaces/default/pods`.
5. Liveness/readiness probe của apiserver gọi `/livez`, `/readyz` không xác thực. Dùng `--authentication-config` với `anonymous.enabled: true` và `conditions` chỉ ra 3 path đó (tính năng `AnonymousAuthConfigurableEndpoints`, xem mục anonymous requests trong tài liệu Authenticating).
6. Mục 3.
7. `grep -E 'authorization-mode|admission' kube-apiserver.yaml`.

</details>

## Tài liệu chính thức

- [RBAC Good Practices](https://kubernetes.io/docs/concepts/security/rbac-good-practices/)
- [Service Accounts](https://kubernetes.io/docs/concepts/security/service-accounts/), [Configure Service Accounts for Pods](https://kubernetes.io/docs/tasks/configure-pod-container/configure-service-account/)
- [Controlling Access to the Kubernetes API](https://kubernetes.io/docs/concepts/security/controlling-access/)
- [Authenticating – anonymous requests](https://kubernetes.io/docs/reference/access-authn-authz/authentication/#anonymous-requests)
- [Admission Controllers](https://kubernetes.io/docs/reference/access-authn-authz/admission-controllers/)
- [Upgrading kubeadm clusters](https://kubernetes.io/docs/tasks/administer-cluster/kubeadm/kubeadm-upgrade/)
