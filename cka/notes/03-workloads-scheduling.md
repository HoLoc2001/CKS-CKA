# CKA 03 – Workloads & Scheduling

**Domain:** Workloads & Scheduling (15%) · **Lộ trình:** [Tuần 4](../lo-trinh-cka.md)

Mục tiêu sau bài này:
- Rolling update và rollback Deployment.
- Cấu hình ứng dụng bằng ConfigMap và Secret.
- Dùng đúng các workload: Deployment, DaemonSet, StatefulSet, Job, CronJob; probe; sidecar/init container.
- Autoscaling với HPA.
- Điều khiển nơi pod chạy: requests/limits, LimitRange, ResourceQuota, nodeSelector, affinity, taint/toleration, PriorityClass.

---

## 1. Sinh YAML nhanh

```bash
export do="--dry-run=client -o yaml"
kubectl run nginx --image=nginx $do > pod.yaml
kubectl create deploy web --image=nginx:1.27 --replicas=3 $do > deploy.yaml
kubectl create job pi --image=perl -- perl -Mbignum=bpi -wle 'print bpi(100)'
kubectl create cronjob backup --image=busybox --schedule="*/5 * * * *" -- date
kubectl create configmap app-cfg --from-literal=MODE=prod --from-file=app.conf
kubectl create secret generic db --from-literal=PASSWORD=s3cret
kubectl explain deploy.spec.strategy.rollingUpdate
```

## 2. Deployment: rolling update và rollback

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 4
  selector:
    matchLabels: { app: web }
  strategy:
    type: RollingUpdate          # hoặc Recreate (xóa hết rồi tạo mới)
    rollingUpdate:
      maxSurge: 1                # được tạo dư tối đa 1 pod
      maxUnavailable: 0          # không được giảm số pod sẵn sàng
  template:
    metadata:
      labels: { app: web }
    spec:
      containers:
      - name: nginx
        image: nginx:1.26
        ports:
        - containerPort: 80
```

```bash
kubectl set image deploy/web nginx=nginx:1.27          # kích hoạt rollout
kubectl annotate deploy/web kubernetes.io/change-cause="update to 1.27"
kubectl rollout status deploy/web
kubectl rollout history deploy/web
kubectl rollout history deploy/web --revision=2
kubectl rollout undo deploy/web                        # về revision trước
kubectl rollout undo deploy/web --to-revision=1
kubectl rollout pause deploy/web                       # gom nhiều thay đổi
kubectl rollout resume deploy/web
kubectl rollout restart deploy/web                     # tạo lại toàn bộ pod
kubectl scale deploy/web --replicas=6
```

Mỗi lần đổi `spec.template` tạo một ReplicaSet mới; rollback chính là scale ReplicaSet cũ lên lại.

## 3. ConfigMap và Secret

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: app
spec:
  containers:
  - name: app
    image: busybox
    command: ["sh", "-c", "env; cat /etc/app/app.conf; sleep 3600"]
    env:
    - name: MODE                       # một key cụ thể
      valueFrom:
        configMapKeyRef: { name: app-cfg, key: MODE }
    - name: DB_PASSWORD
      valueFrom:
        secretKeyRef: { name: db, key: PASSWORD }
    envFrom:                           # toàn bộ key thành biến môi trường
    - configMapRef: { name: app-cfg }
    volumeMounts:
    - name: cfg
      mountPath: /etc/app              # mỗi key là một file
      readOnly: true
    - name: secret
      mountPath: /etc/secret
  volumes:
  - name: cfg
    configMap:
      name: app-cfg
  - name: secret
    secret:
      secretName: db
      defaultMode: 0400
```

Lưu ý:
- Secret chỉ **mã hóa base64**, không phải mã hóa thật: `kubectl get secret db -o jsonpath='{.data.PASSWORD}' | base64 -d`.
- Mount dạng volume thì tự cập nhật khi ConfigMap đổi (trừ khi dùng `subPath`); biến môi trường thì **không**, phải restart pod.
- `immutable: true` để khóa ConfigMap/Secret không cho sửa.

## 4. Các primitive tự phục hồi

| Workload | Khi nào dùng |
|---|---|
| Deployment | Ứng dụng stateless |
| StatefulSet | Pod cần tên cố định (`db-0`, `db-1`), volume riêng từng pod, thứ tự khởi động; cần headless Service |
| DaemonSet | Một pod trên mỗi node (agent log, CNI, kube-proxy) |
| Job | Chạy đến khi xong (`completions`, `parallelism`, `backoffLimit`) |
| CronJob | Job theo lịch |

### Probe

```yaml
    startupProbe:              # app khởi động chậm: chặn liveness cho tới khi thành công
      httpGet: { path: /healthz, port: 8080 }
      failureThreshold: 30
      periodSeconds: 10
    livenessProbe:             # fail → kubelet restart container
      httpGet: { path: /healthz, port: 8080 }
      periodSeconds: 10
    readinessProbe:            # fail → pod bị gỡ khỏi endpoint của Service
      tcpSocket: { port: 8080 }
      initialDelaySeconds: 5
```

Ngoài `httpGet`, `tcpSocket` còn có `exec` (`command: ["cat", "/tmp/ready"]`) và `grpc`.

### Init container và sidecar

```yaml
spec:
  initContainers:
  - name: wait-db                       # chạy tuần tự, xong mới tới container chính
    image: busybox
    command: ["sh", "-c", "until nslookup db; do sleep 2; done"]
  - name: log-shipper                   # sidecar "native": restartPolicy Always
    image: busybox
    restartPolicy: Always
    command: ["sh", "-c", "tail -F /var/log/app/app.log"]
    volumeMounts: [{ name: logs, mountPath: /var/log/app }]
  containers:
  - name: app
    image: busybox
    command: ["sh", "-c", "while true; do date >> /var/log/app/app.log; sleep 5; done"]
    volumeMounts: [{ name: logs, mountPath: /var/log/app }]
  volumes:
  - name: logs
    emptyDir: {}
```

Sidecar native (init container có `restartPolicy: Always`) khởi động trước container chính, chạy song song suốt vòng đời pod và không chặn Job hoàn thành. Cách cũ là thêm container thứ hai vào `containers`, vẫn được chấp nhận nếu đề không yêu cầu.

```bash
kubectl logs app -c log-shipper      # log của một container cụ thể
```

## 5. Autoscaling

HPA cần **metrics-server** và container phải khai báo `resources.requests` (HPA tính % theo request).

```bash
kubectl top nodes                    # kiểm tra metrics-server chạy chưa
kubectl autoscale deploy web --min=2 --max=10 --cpu=50%
# kubectl bản cũ dùng --cpu-percent=50
kubectl get hpa -w
```

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: web
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: web
  minReplicas: 2
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 50
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 300
```

Sinh tải để thử:

```bash
kubectl run load --rm -it --image=busybox -- sh -c "while true; do wget -q -O- http://web; done"
```

**VPA** (VerticalPodAutoscaler) là add-on riêng, chỉnh requests/limits theo thực tế; chỉ cần biết khái niệm. Kubernetes hiện cũng hỗ trợ **đổi CPU/memory của pod tại chỗ** (in-place resize) qua subresource `resize`: `kubectl patch pod app --subresource resize -p '{"spec":{"containers":[{"name":"app","resources":{"requests":{"cpu":"200m"}}}]}}'`.

## 6. Tài nguyên: requests, limits, LimitRange, ResourceQuota

```yaml
    resources:
      requests: { cpu: "100m", memory: "128Mi" }   # scheduler dùng để chọn node
      limits:   { cpu: "500m", memory: "256Mi" }   # vượt memory → OOMKilled; vượt CPU → bị throttle
```

QoS class: `Guaranteed` (requests = limits cho mọi container), `Burstable`, `BestEffort` (không khai báo gì, bị evict đầu tiên).

```yaml
apiVersion: v1
kind: LimitRange              # giá trị mặc định/tối thiểu/tối đa cho từng container
metadata:
  name: defaults
  namespace: dev
spec:
  limits:
  - type: Container
    default:        { cpu: "500m", memory: "256Mi" }   # limit mặc định
    defaultRequest: { cpu: "100m", memory: "128Mi" }
    max:            { cpu: "1",    memory: "1Gi" }
---
apiVersion: v1
kind: ResourceQuota           # tổng cho cả namespace
metadata:
  name: quota
  namespace: dev
spec:
  hard:
    pods: "10"
    requests.cpu: "4"
    requests.memory: 8Gi
    limits.memory: 16Gi
    persistentvolumeclaims: "5"
```

```bash
kubectl create quota quota --hard=pods=10,requests.cpu=4 -n dev
kubectl describe quota -n dev
```

Khi namespace có ResourceQuota cho cpu/memory, pod **phải** khai báo requests/limits (hoặc có LimitRange cấp mặc định), nếu không sẽ bị từ chối.

## 7. Scheduling

### nodeName và nodeSelector

```yaml
spec:
  nodeName: worker1          # bỏ qua scheduler, gán thẳng
---
spec:
  nodeSelector:
    disktype: ssd            # node phải có label này
```

```bash
kubectl label node worker1 disktype=ssd
kubectl get nodes --show-labels
kubectl label node worker1 disktype-        # xóa label
```

### Node affinity

```yaml
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:     # bắt buộc
        nodeSelectorTerms:
        - matchExpressions:
          - key: disktype
            operator: In
            values: ["ssd", "nvme"]
      preferredDuringSchedulingIgnoredDuringExecution:    # ưu tiên
      - weight: 50
        preference:
          matchExpressions:
          - key: zone
            operator: In
            values: ["a"]
```

### Pod affinity và anti-affinity

```yaml
spec:
  affinity:
    podAntiAffinity:                 # không đặt 2 pod web cùng một node
      requiredDuringSchedulingIgnoredDuringExecution:
      - labelSelector:
          matchLabels: { app: web }
        topologyKey: kubernetes.io/hostname
    podAffinity:                     # đặt gần pod cache
      preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 100
        podAffinityTerm:
          labelSelector:
            matchLabels: { app: cache }
          topologyKey: kubernetes.io/hostname
```

Muốn rải đều theo zone/node, có thể dùng `topologySpreadConstraints` (maxSkew, topologyKey, whenUnsatisfiable).

### Taint và toleration

Taint đặt trên **node** để đẩy pod ra; toleration đặt trên **pod** để được phép vào.

```bash
kubectl taint nodes worker2 gpu=true:NoSchedule
kubectl taint nodes worker2 gpu=true:NoSchedule-     # gỡ taint
kubectl describe node cp1 | grep -i taint            # control plane: node-role.kubernetes.io/control-plane:NoSchedule
```

| Effect | Ý nghĩa |
|---|---|
| NoSchedule | Pod mới không tolerate thì không được lên |
| PreferNoSchedule | Cố tránh, không bắt buộc |
| NoExecute | Đuổi cả pod đang chạy không tolerate |

```yaml
spec:
  tolerations:
  - key: gpu
    operator: Equal
    value: "true"
    effect: NoSchedule
  nodeSelector:            # toleration chỉ "cho phép", muốn ép vào node đó phải kết hợp selector/affinity
    gpu: "true"
```

Chạy pod trên control plane: thêm toleration `node-role.kubernetes.io/control-plane` với `operator: Exists`, `effect: NoSchedule`.

### PriorityClass

```yaml
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: high
value: 100000
globalDefault: false
description: "Ứng dụng quan trọng"
---
# trong pod
spec:
  priorityClassName: high
```

Khi thiếu tài nguyên, scheduler có thể **preempt** (đuổi) pod ưu tiên thấp để chỗ cho pod ưu tiên cao.

### PodDisruptionBudget

```bash
kubectl create pdb web-pdb --selector=app=web --min-available=2
```

PDB chặn `drain` evict quá nhiều pod cùng lúc.

---

## Bài tập thực hành

1. Tạo deployment `api` image `nginx:1.26`, 3 replica, `maxSurge=2`, `maxUnavailable=0`. Update lên `nginx:1.27`, rồi rollback về `1.26`. Ghi revision hiện tại vào `/opt/api-revision.txt`.
2. Tạo ConfigMap `web-cfg` từ file `index.html` và mount vào `/usr/share/nginx/html` của pod nginx. Kiểm tra bằng `curl`.
3. Tạo CronJob chạy mỗi 2 phút, giữ lại 3 job thành công gần nhất, mỗi job tối đa chạy 30 giây.
4. Tạo HPA cho `api`: min 2, max 6, CPU 60%. Vì sao HPA báo `<unknown>`?
5. Gắn taint `env=prod:NoSchedule` cho `worker1`. Tạo pod chỉ chạy trên `worker1`.
6. Deployment `web` 3 replica, mỗi node tối đa 1 pod. Nếu cluster chỉ có 2 worker thì pod thứ 3 ở trạng thái gì?
7. Namespace `quota-test` có ResourceQuota `pods=2`. Tạo deployment 3 replica và tìm thông báo lỗi.
8. Thêm sidecar native vào pod để đọc log từ file chung.

<details>
<summary>Gợi ý đáp án</summary>

1. `kubectl rollout history deploy/api | tail -2` để xem revision.
2. `kubectl create cm web-cfg --from-file=index.html`, mount volume configMap.
3. `schedule: "*/2 * * * *"`, `successfulJobsHistoryLimit: 3`, `jobTemplate.spec.activeDeadlineSeconds: 30`.
4. Chưa có metrics-server, hoặc container chưa khai báo `resources.requests.cpu`.
5. Pod cần toleration `env=prod:NoSchedule` **và** `nodeSelector`/affinity `kubernetes.io/hostname: worker1`.
6. `Pending`, describe thấy `didn't match pod anti-affinity rules`.
7. Pod thứ 3 không được tạo; xem `kubectl describe rs` hoặc `kubectl get events -n quota-test`: `exceeded quota`.
8. Mục 4.

</details>

## Tài liệu chính thức

- [Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [ConfigMaps](https://kubernetes.io/docs/concepts/configuration/configmap/), [Secrets](https://kubernetes.io/docs/concepts/configuration/secret/)
- [Sidecar containers](https://kubernetes.io/docs/concepts/workloads/pods/sidecar-containers/)
- [Horizontal Pod Autoscaling](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/)
- [Assigning Pods to Nodes](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/)
- [Taints and Tolerations](https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/)
- [Resource Quotas](https://kubernetes.io/docs/concepts/policy/resource-quotas/), [Limit Ranges](https://kubernetes.io/docs/concepts/policy/limit-range/)
