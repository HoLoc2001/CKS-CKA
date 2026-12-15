# CKA 02 – RBAC, Helm, Kustomize, CRD và Operator

**Domain:** Cluster Architecture, Installation & Configuration (25%) · **Lộ trình:** [Tuần 3](../lo-trinh-cka.md)

Mục tiêu sau bài này:
- Cấp quyền cho user và ServiceAccount bằng Role/ClusterRole, kiểm tra bằng `kubectl auth can-i`.
- Tạo user mới bằng CertificateSigningRequest.
- Cài, nâng cấp, rollback ứng dụng bằng Helm; tùy biến manifest bằng Kustomize.
- Hiểu CRD và Operator, cài một operator.

---

## 1. Xác thực và phân quyền

Mỗi request tới apiserver đi qua 3 bước:

1. **Authentication** – bạn là ai? (client cert, token của ServiceAccount, OIDC…)
2. **Authorization** – bạn được làm gì? (kubeadm bật `--authorization-mode=Node,RBAC`)
3. **Admission** – request có hợp lệ không, có cần sửa không? (LimitRange, ResourceQuota, PodSecurity…)

Kubernetes **không có object User**. User chỉ là chuỗi `CN` trong client cert (group là `O`), hoặc định danh từ OIDC. ServiceAccount thì là object thật, dùng cho pod.

## 2. RBAC

| Object | Phạm vi | Dùng để |
|---|---|---|
| Role | Namespace | Định nghĩa quyền trong một namespace |
| ClusterRole | Cluster | Quyền trên resource cluster-scoped (nodes, pv…) hoặc dùng lại cho nhiều namespace |
| RoleBinding | Namespace | Gán Role **hoặc ClusterRole** cho subject trong một namespace |
| ClusterRoleBinding | Cluster | Gán ClusterRole cho subject trên toàn cluster |

Mẹo: RoleBinding trỏ tới ClusterRole thì quyền chỉ có hiệu lực trong namespace của RoleBinding. Đây là cách dùng lại một ClusterRole cho nhiều namespace.

### Tạo nhanh bằng lệnh imperative

```bash
# Role chỉ đọc pod trong namespace dev
kubectl create role pod-reader --verb=get,list,watch --resource=pods -n dev
kubectl create rolebinding dev-pod-reader --role=pod-reader --user=dev -n dev

# ClusterRole đọc deployments mọi namespace, gán cho ServiceAccount
kubectl create sa deploy-viewer -n ops
kubectl create clusterrole deploy-reader --verb=get,list,watch --resource=deployments.apps
kubectl create clusterrolebinding deploy-viewer --clusterrole=deploy-reader \
  --serviceaccount=ops:deploy-viewer

# Kiểm tra
kubectl auth can-i list pods -n dev --as=dev                       # yes
kubectl auth can-i delete pods -n dev --as=dev                     # no
kubectl auth can-i list deployments -A --as=system:serviceaccount:ops:deploy-viewer
kubectl auth can-i --list --as=dev -n dev                          # liệt kê mọi quyền
```

### YAML tương ứng

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
  namespace: dev
rules:
- apiGroups: [""]            # "" = core API group (pods, services, configmaps…)
  resources: ["pods", "pods/log"]
  verbs: ["get", "list", "watch"]
- apiGroups: ["apps"]
  resources: ["deployments"]
  resourceNames: ["web"]     # chỉ được thao tác deployment tên web
  verbs: ["get", "update", "patch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: dev-pod-reader
  namespace: dev
subjects:
- kind: User
  name: dev
  apiGroup: rbac.authorization.k8s.io
- kind: ServiceAccount
  name: ci-bot
  namespace: dev
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

Ghi nhớ:
- Tìm `apiGroup` của một resource: `kubectl api-resources | grep -i deploy` (cột APIVERSION).
- `roleRef` **không sửa được**, muốn đổi phải xóa và tạo lại binding.
- Subresource viết dạng `pods/log`, `pods/exec`, `deployments/scale`.

## 3. Tạo user bằng CSR

```bash
# 1. Tạo key và CSR (CN = tên user, O = group)
openssl genrsa -out dev.key 2048
openssl req -new -key dev.key -out dev.csr -subj "/CN=dev/O=developers"

# 2. Gửi CSR lên Kubernetes
cat <<EOF | kubectl apply -f -
apiVersion: certificates.k8s.io/v1
kind: CertificateSigningRequest
metadata:
  name: dev
spec:
  request: $(base64 -w0 < dev.csr)
  signerName: kubernetes.io/kube-apiserver-client
  expirationSeconds: 86400
  usages: ["client auth"]
EOF

# 3. Duyệt và lấy cert
kubectl get csr
kubectl certificate approve dev
kubectl get csr dev -o jsonpath='{.status.certificate}' | base64 -d > dev.crt

# 4. Thêm vào kubeconfig
kubectl config set-credentials dev --client-key=dev.key --client-certificate=dev.crt --embed-certs=true
kubectl config set-context dev@kubernetes --cluster=kubernetes --user=dev --namespace=dev
kubectl --context dev@kubernetes get pods
```

## 4. ServiceAccount

```bash
kubectl create sa app-sa -n dev
kubectl create token app-sa -n dev --duration=1h     # token ngắn hạn (TokenRequest API)
```

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: app
  namespace: dev
spec:
  serviceAccountName: app-sa
  automountServiceAccountToken: true    # token được mount ở /var/run/secrets/kubernetes.io/serviceaccount/
  containers:
  - name: app
    image: busybox
    command: ["sleep", "3600"]
```

```bash
kubectl exec -n dev app -- ls /var/run/secrets/kubernetes.io/serviceaccount/   # ca.crt namespace token
kubectl auth can-i list pods -n dev --as=system:serviceaccount:dev:app-sa      # kiểm tra quyền của SA
```

## 5. Helm

Helm là trình quản lý gói: một **chart** là bộ template YAML, một **release** là một lần cài chart vào cluster.

```bash
helm repo add podinfo https://stefanprodan.github.io/podinfo
helm repo update
helm search repo podinfo --versions | head
helm show values podinfo/podinfo > values.yaml          # xem các giá trị cấu hình được

helm install web podinfo/podinfo -n web --create-namespace \
  --set replicaCount=2 --set service.type=NodePort
helm install web2 podinfo/podinfo -n web -f my-values.yaml --version <phiên-bản>

helm list -A                     # liệt kê release
helm status web -n web
helm get values web -n web        # values đã dùng
helm get manifest web -n web      # YAML đã render

helm upgrade web podinfo/podinfo -n web --set replicaCount=3
helm history web -n web
helm rollback web 1 -n web
helm uninstall web -n web

# Render ra YAML mà không cài (hữu ích để xem hoặc apply thủ công)
helm template web podinfo/podinfo --set replicaCount=2 > web.yaml

# Chart cục bộ hoặc OCI registry
helm install myapp ./mychart
helm install argo oci://ghcr.io/argoproj/argo-helm/argo-cd --version <ver>
```

Câu hỏi thi thường gặp: cài chart vào namespace cụ thể với một giá trị tùy chỉnh, nâng cấp release, tìm và gỡ release đang ở trạng thái lỗi (`helm list -A --failed`, `helm list -A --pending`).

## 6. Kustomize

Kustomize có sẵn trong kubectl (`kubectl apply -k`, `kubectl kustomize`). Không dùng template mà dùng **base + overlay + patch**.

```
app/
├── base/
│   ├── kustomization.yaml
│   ├── deployment.yaml
│   └── service.yaml
└── overlays/
    └── prod/
        ├── kustomization.yaml
        └── replicas-patch.yaml
```

```yaml
# base/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
- deployment.yaml
- service.yaml
labels:
- pairs:
    app: web
  includeSelectors: true
```

```yaml
# overlays/prod/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
namespace: prod
namePrefix: prod-
resources:
- ../../base
images:
- name: nginx
  newTag: "1.27"
patches:
- path: replicas-patch.yaml
configMapGenerator:
- name: web-config
  literals:
  - LOG_LEVEL=info
```

```yaml
# overlays/prod/replicas-patch.yaml  (strategic merge patch)
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 5
```

```bash
kubectl kustomize overlays/prod        # xem kết quả render
kubectl apply -k overlays/prod
kubectl delete -k overlays/prod
```

## 7. CRD và Operator

- **CRD (CustomResourceDefinition)** mở rộng API: sau khi tạo CRD, bạn có thể `kubectl get <kind-mới>`.
- **Operator** = CRD + controller tự viết, theo dõi custom resource và thực thi logic (tạo DB, cấp cert…). Ví dụ: cert-manager, Prometheus Operator, CloudNativePG.

```yaml
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  name: backups.example.com        # <plural>.<group>
spec:
  group: example.com
  scope: Namespaced
  names:
    plural: backups
    singular: backup
    kind: Backup
    shortNames: ["bk"]
  versions:
  - name: v1
    served: true
    storage: true
    schema:
      openAPIV3Schema:
        type: object
        properties:
          spec:
            type: object
            properties:
              schedule: { type: string }
              retention: { type: integer }
```

```yaml
apiVersion: example.com/v1
kind: Backup
metadata:
  name: nightly
spec:
  schedule: "0 2 * * *"
  retention: 7
```

```bash
kubectl get crd
kubectl get crd | grep cert-manager
kubectl explain backup.spec
kubectl get backups -A

# Cài một operator bằng Helm (cert-manager)
helm repo add jetstack https://charts.jetstack.io && helm repo update
helm install cert-manager jetstack/cert-manager -n cert-manager --create-namespace \
  --set crds.enabled=true
kubectl get crd | grep cert-manager.io
kubectl api-resources --api-group=cert-manager.io
```

---

## Bài tập thực hành

1. Tạo user `jane` bằng CSR, chỉ được `create, get, list, delete` deployments trong namespace `team-a`. Kiểm tra bằng `auth can-i`.
2. Tạo ServiceAccount `monitor` trong namespace `ops`, cho phép `get, list` nodes (cluster-scoped). Vì sao phải dùng ClusterRoleBinding?
3. Có ClusterRole `view` sẵn trong cluster. Cho ServiceAccount `ops:monitor` quyền `view` **chỉ** trong namespace `team-a`.
4. Cài chart `podinfo/podinfo` tên `frontend` vào namespace `web` với 3 replica. Nâng lên 5 replica, rồi rollback về revision 1.
5. Viết Kustomize overlay `staging` đặt namespace `staging`, đổi image nginx sang tag `1.26`, thêm label `env=staging`.
6. Liệt kê tất cả CRD của cert-manager và cho biết `Certificate` là namespaced hay cluster-scoped.

<details>
<summary>Gợi ý đáp án</summary>

1. Mục 3 để tạo user; `kubectl create role deploy-mgr --verb=create,get,list,delete --resource=deployments -n team-a` + rolebinding `--user=jane`.
2. Nodes là resource cluster-scoped, Role/RoleBinding chỉ có hiệu lực trong namespace nên không cấp được quyền trên nodes.
3. `kubectl create rolebinding monitor-view --clusterrole=view --serviceaccount=ops:monitor -n team-a`.
4. `helm install frontend podinfo/podinfo -n web --create-namespace --set replicaCount=3`, `helm upgrade ... --set replicaCount=5`, `helm rollback frontend 1 -n web`.
5. Dùng `namespace:`, `images:` và `labels:` trong `kustomization.yaml` như mục 6.
6. `kubectl api-resources --api-group=cert-manager.io` (cột NAMESPACED).

</details>

## Tài liệu chính thức

- [Using RBAC Authorization](https://kubernetes.io/docs/reference/access-authn-authz/rbac/)
- [Certificates and Certificate Signing Requests](https://kubernetes.io/docs/reference/access-authn-authz/certificate-signing-requests/)
- [Helm docs](https://helm.sh/docs/)
- [Declarative management using Kustomize](https://kubernetes.io/docs/tasks/manage-kubernetes-objects/kustomization/)
- [Custom Resources](https://kubernetes.io/docs/concepts/extend-kubernetes/api-extension/custom-resources/), [Operator pattern](https://kubernetes.io/docs/concepts/extend-kubernetes/operator/)
