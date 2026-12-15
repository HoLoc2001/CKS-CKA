# CKS 05 – Supply Chain Security

**Domain:** Supply Chain Security (20%) · **Lộ trình:** [Tuần 5](../lo-trinh-cks.md)

Mục tiêu sau bài này:
- Viết Dockerfile tạo image nhỏ, an toàn.
- Hiểu chuỗi cung ứng: SBOM, CI/CD, artifact registry; tạo và đọc SBOM.
- Chỉ cho phép image từ registry tin cậy (ImagePolicyWebhook, ValidatingAdmissionPolicy, Kyverno/Gatekeeper); ký và xác minh image.
- Phân tích tĩnh manifest và image bằng Kubesec, KubeLinter, Trivy.

---

## 1. Giảm kích thước base image

Image càng ít thứ, càng ít lỗ hổng và càng ít công cụ cho kẻ tấn công.

Dockerfile **không tốt**:

```dockerfile
FROM ubuntu:latest
RUN apt-get update && apt-get install -y golang curl vim
COPY . /app
RUN cd /app && go build -o server .
CMD ["/app/server"]
```

Dockerfile **tốt**:

```dockerfile
# Stage 1: build
FROM golang:1.24-alpine AS build
WORKDIR /src
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 go build -ldflags="-s -w" -o /server .

# Stage 2: runtime tối giản, pin bằng digest
FROM gcr.io/distroless/static-debian12:nonroot@sha256:<digest>
COPY --from=build /server /server
USER 65532:65532
ENTRYPOINT ["/server"]
```

Checklist:
- **Multi-stage build**: chỉ copy binary sang image cuối.
- Base image nhỏ: `distroless`, `alpine`, `scratch`, hoặc image "hardened" có sẵn.
- **Pin phiên bản**: tag cụ thể (không `latest`), tốt nhất là digest `@sha256:`.
- **Không chạy root**: `USER` với UID khác 0.
- Không cài công cụ thừa (curl, vim, shell nếu có thể), không để secret trong image (`ENV PASSWORD=...`, `COPY .env`).
- Gộp lệnh `RUN` và dọn cache (`rm -rf /var/lib/apt/lists/*`) nếu dùng distro đầy đủ.

Dạng câu hỏi: "Sửa Dockerfile/Pod này để khắc phục 2–3 vấn đề bảo mật" (đổi base image sang tag cụ thể, thêm `USER`, xóa `ENV` chứa secret, bỏ `privileged`).

## 2. Hiểu chuỗi cung ứng

```
Mã nguồn → CI build → Image → Registry → Admission (kiểm tra, xác minh chữ ký) → Cluster
   ▲          ▲         ▲         ▲                ▲
 review    runner     SBOM +    registry       policy chỉ cho
 code      an toàn    quét CVE   riêng, ký      registry tin cậy
```

**SBOM (Software Bill of Materials)**: danh sách mọi package/thư viện trong image. Hai định dạng chính: **SPDX** và **CycloneDX**.

```bash
# Trivy
trivy image --format cyclonedx --output sbom.cdx.json nginx:1.27
trivy image --format spdx-json --output sbom.spdx.json nginx:1.27
trivy sbom sbom.cdx.json                         # quét CVE từ SBOM có sẵn

# bom (kubernetes-sigs/bom)
bom generate --image registry.k8s.io/kube-apiserver:v1.37.0 --format json --output apiserver.spdx.json
bom document outline apiserver.spdx.json

# syft
syft nginx:1.27 -o spdx-json > sbom.json

# Tìm image có chứa package/phiên bản cụ thể (dạng câu hỏi hay gặp)
grep -i '"name": "libcrypto3"' -A3 sbom.spdx.json
```

Artifact repository: dùng registry riêng (Harbor, ECR, Artifact Registry…) có quét CVE, phân quyền push/pull; kéo image bằng `imagePullSecrets`.

## 3. Bảo vệ chuỗi cung ứng

### 3.1 ValidatingAdmissionPolicy (có sẵn trong Kubernetes, dùng CEL)

Chỉ cho phép image từ `registry.example.com`:

```yaml
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicy
metadata:
  name: allowed-registry
spec:
  failurePolicy: Fail
  matchConstraints:
    resourceRules:
    - apiGroups: [""]
      apiVersions: ["v1"]
      operations: ["CREATE", "UPDATE"]
      resources: ["pods"]
  validations:
  - expression: >-
      object.spec.containers.all(c, c.image.startsWith('registry.example.com/')) &&
      (!has(object.spec.initContainers) ||
       object.spec.initContainers.all(c, c.image.startsWith('registry.example.com/')))
    message: "Chỉ được dùng image từ registry.example.com"
---
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicyBinding
metadata:
  name: allowed-registry
spec:
  policyName: allowed-registry
  validationActions: ["Deny"]          # hoặc Warn, Audit
  matchResources:
    namespaceSelector:
      matchLabels:
        kubernetes.io/metadata.name: prod
```

Ví dụ khác: cấm tag `latest`: `object.spec.containers.all(c, !c.image.endsWith(':latest') && c.image.contains(':'))`.

### 3.2 ImagePolicyWebhook

Admission plugin gửi thông tin image tới một webhook bên ngoài để quyết định. Câu hỏi thi thường đã có sẵn webhook và file cấu hình chưa hoàn chỉnh; bạn phải bật plugin và sửa cấu hình.

```yaml
# /etc/kubernetes/policywebhook/admission-config.yaml
apiVersion: apiserver.config.k8s.io/v1
kind: AdmissionConfiguration
plugins:
- name: ImagePolicyWebhook
  configuration:
    imagePolicy:
      kubeConfigFile: /etc/kubernetes/policywebhook/kubeconf
      allowTTL: 100
      denyTTL: 50
      retryBackoff: 500
      defaultAllow: false        # webhook không trả lời → TỪ CHỐI (an toàn)
```

```yaml
# /etc/kubernetes/policywebhook/kubeconf – kubeconfig trỏ tới webhook
apiVersion: v1
kind: Config
clusters:
- name: image-checker
  cluster:
    certificate-authority: /etc/kubernetes/policywebhook/external-cert.pem
    server: https://image-checker.example.com:8080/image_policy
contexts:
- name: image-checker
  context:
    cluster: image-checker
    user: api-server
current-context: image-checker
users:
- name: api-server
  user:
    client-certificate: /etc/kubernetes/policywebhook/apiserver-client-cert.pem
    client-key: /etc/kubernetes/policywebhook/apiserver-client-key.pem
```

```yaml
# kube-apiserver.yaml (trích)
    - --enable-admission-plugins=NodeRestriction,ImagePolicyWebhook
    - --admission-control-config-file=/etc/kubernetes/policywebhook/admission-config.yaml
    volumeMounts:
    - { name: policywebhook, mountPath: /etc/kubernetes/policywebhook, readOnly: true }
  volumes:
  - name: policywebhook
    hostPath: { path: /etc/kubernetes/policywebhook, type: DirectoryOrCreate }
```

Kiểm tra: với `defaultAllow: false` và webhook không chạy, `kubectl run test --image=nginx` phải bị từ chối.

### 3.3 Kyverno và OPA Gatekeeper

Hai policy engine phổ biến chạy dưới dạng admission webhook.

```yaml
# Kyverno
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: restrict-registries
spec:
  validationFailureAction: Enforce
  rules:
  - name: allowed-registry
    match:
      any:
      - resources:
          kinds: ["Pod"]
    validate:
      message: "Image phải từ registry.example.com"
      pattern:
        spec:
          containers:
          - image: "registry.example.com/*"
```

Gatekeeper dùng `ConstraintTemplate` (viết bằng Rego) + `Constraint`. Thư viện mẫu có sẵn template `k8sallowedrepos`.

### 3.4 Ký và xác minh image với cosign

```bash
cosign generate-key-pair                              # cosign.key, cosign.pub
cosign sign --key cosign.key registry.example.com/app@sha256:<digest>
cosign verify --key cosign.pub registry.example.com/app:1.0

# Keyless (OIDC + Sigstore), dùng nhiều trong CI
cosign sign registry.example.com/app@sha256:<digest>
cosign verify --certificate-identity=<email> --certificate-oidc-issuer=<issuer> registry.example.com/app:1.0
```

Bắt buộc chữ ký khi deploy: Kyverno `verifyImages`, Sigstore policy-controller, hoặc Connaisseur.

Dùng **digest** thay tag trong manifest để chắc image không bị thay đổi: `image: nginx@sha256:...`.

## 4. Phân tích tĩnh

### Kubesec: chấm điểm manifest

```bash
kubesec scan pod.yaml
docker run -i kubesec/kubesec:v2 scan /dev/stdin < pod.yaml
```

Kết quả JSON có `score`, `critical` (ví dụ `containers[] .securityContext .privileged == true`), `advise` (gợi ý tăng điểm: `runAsNonRoot`, `readOnlyRootFilesystem`, `resources.limits`…).

### KubeLinter

```bash
kube-linter lint deploy.yaml
kube-linter lint ./manifests/
kube-linter checks list
kube-linter lint --include run-as-non-root,no-read-only-root-fs deploy.yaml
```

### Trivy

```bash
# Quét lỗ hổng image
trivy image nginx:1.19
trivy image --severity HIGH,CRITICAL nginx:1.19
trivy image --severity CRITICAL --ignore-unfixed -q nginx:1.19
trivy image --scanners vuln,secret myapp:1.0

# Quét cấu hình (Dockerfile, YAML, Helm, Terraform)
trivy config ./manifests/
trivy config Dockerfile

# Quét cả cluster
trivy k8s --report summary
```

Dạng câu hỏi hay gặp: "Trong namespace X có nhiều pod. Xóa các pod dùng image có lỗ hổng HIGH hoặc CRITICAL."

```bash
kubectl get pods -n X -o custom-columns=NAME:.metadata.name,IMAGE:.spec.containers[*].image
for img in $(kubectl get pods -n X -o jsonpath='{.items[*].spec.containers[*].image}' | tr ' ' '\n' | sort -u); do
  echo "== $img"; trivy image -q --severity HIGH,CRITICAL "$img" | grep -E 'Total|CVE-' | head -3
done
kubectl delete pod <pod> -n X
```

Lưu ý: kết quả quét thay đổi theo cơ sở dữ liệu CVE, trên máy thi có thể cần `--skip-db-update` hoặc `--offline-scan` nếu không có mạng (đề sẽ nói).

---

## Bài tập thực hành

1. Sửa Dockerfile ở mục 1 (bản không tốt) thành multi-stage, non-root, pin tag.
2. Sinh SBOM SPDX cho `registry.k8s.io/kube-controller-manager:v1.37.0`, tìm phiên bản của một thư viện Go cụ thể trong đó.
3. Viết ValidatingAdmissionPolicy cấm image không có tag hoặc dùng tag `latest` trong namespace `prod`. Thử với `nginx` và `nginx:latest`.
4. Bật ImagePolicyWebhook với `defaultAllow: false`. Chứng minh pod bị từ chối khi webhook không phản hồi.
5. Ký một image trong registry local bằng cosign, verify thành công; thử verify với key khác để thấy lỗi.
6. Chạy Kubesec trên một pod có `privileged: true`, sửa cho điểm dương.
7. Namespace `scan` có 4 pod dùng image khác nhau; xóa pod có lỗ hổng CRITICAL.

<details>
<summary>Gợi ý đáp án</summary>

1. Xem Dockerfile "tốt" ở mục 1.
2. `bom generate --image ... --format json --output cm.spdx.json`, hoặc `trivy image --format spdx-json`; dùng `grep` hoặc `jq`.
3. Expression: `object.spec.containers.all(c, c.image.contains(':') && !c.image.endsWith(':latest'))` (lưu ý image có registry kèm cổng như `reg:5000/app` sẽ chứa `:`, đề thi thường không xét trường hợp này).
4. Mục 3.2. Lỗi dạng `image policy webhook backend denied one or more images` hoặc lỗi kết nối webhook.
5. Mục 3.4.
6. Xóa `privileged`, thêm `runAsNonRoot`, `readOnlyRootFilesystem`, `resources.limits`.
7. Vòng lặp Trivy ở mục 4.

</details>

## Tài liệu chính thức

- [Validating Admission Policy](https://kubernetes.io/docs/reference/access-authn-authz/validating-admission-policy/)
- [ImagePolicyWebhook](https://kubernetes.io/docs/reference/access-authn-authz/admission-controllers/#imagepolicywebhook)
- [Images – good practices](https://kubernetes.io/docs/concepts/containers/images/)
- [Trivy](https://trivy.dev/), [Kubesec](https://kubesec.io/), [KubeLinter](https://docs.kubelinter.io/), [bom](https://github.com/kubernetes-sigs/bom)
- [Sigstore cosign](https://docs.sigstore.dev/cosign/signing/overview/), [Kyverno](https://kyverno.io/docs/), [OPA Gatekeeper](https://open-policy-agent.github.io/gatekeeper/website/docs/)
