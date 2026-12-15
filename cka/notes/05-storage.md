# CKA 05 – Storage

**Domain:** Storage (10%) · **Lộ trình:** [Tuần 6](../lo-trinh-cka.md)

Mục tiêu sau bài này:
- Phân biệt các loại volume và khi nào dùng.
- Tạo PV, PVC, mount vào pod; hiểu binding.
- Cấu hình access mode, reclaim policy.
- Dùng StorageClass và dynamic provisioning, mở rộng volume.

---

## 1. Các loại volume

| Loại | Vòng đời | Dùng cho |
|---|---|---|
| `emptyDir` | Theo pod (mất khi pod bị xóa) | Chia sẻ file giữa container, cache, scratch. `medium: Memory` để dùng RAM |
| `hostPath` | Theo node | Truy cập file trên node (agent, lab). Rủi ro bảo mật, tránh dùng cho app |
| `configMap`, `secret`, `downwardAPI` | Theo object | Đưa cấu hình vào file |
| `projected` | Theo object | Gộp nhiều nguồn (secret + configMap + serviceAccountToken) vào một thư mục |
| `persistentVolumeClaim` | Độc lập với pod | Dữ liệu cần giữ lại |

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: shared
spec:
  containers:
  - name: writer
    image: busybox
    command: ["sh", "-c", "while true; do date >> /data/out.txt; sleep 5; done"]
    volumeMounts: [{ name: data, mountPath: /data }]
  - name: reader
    image: busybox
    command: ["sh", "-c", "tail -F /data/out.txt"]
    volumeMounts: [{ name: data, mountPath: /data, readOnly: true }]
  volumes:
  - name: data
    emptyDir:
      sizeLimit: 100Mi
```

## 2. PersistentVolume và PersistentVolumeClaim

- **PV**: một phần lưu trữ thật trong cluster (cluster-scoped), do admin tạo hoặc do StorageClass tạo động.
- **PVC**: yêu cầu lưu trữ của người dùng (namespaced): cần bao nhiêu, access mode gì, StorageClass nào.
- Kubernetes **bind** PVC với một PV phù hợp (đủ dung lượng, cùng access mode, cùng `storageClassName`). Quan hệ 1-1.

### Static provisioning

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv-data
spec:
  capacity:
    storage: 1Gi
  accessModes: ["ReadWriteOnce"]
  persistentVolumeReclaimPolicy: Retain
  storageClassName: manual
  volumeMode: Filesystem            # hoặc Block
  hostPath:
    path: /mnt/data
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: pvc-data
  namespace: app
spec:
  accessModes: ["ReadWriteOnce"]
  storageClassName: manual          # phải khớp PV; "" nghĩa là chỉ bind PV không có class
  resources:
    requests:
      storage: 500Mi                # PV 1Gi vẫn bind được (>= yêu cầu)
---
apiVersion: v1
kind: Pod
metadata:
  name: app
  namespace: app
spec:
  containers:
  - name: app
    image: nginx
    volumeMounts:
    - name: data
      mountPath: /usr/share/nginx/html
  volumes:
  - name: data
    persistentVolumeClaim:
      claimName: pvc-data
```

```bash
kubectl get pv,pvc -A
kubectl describe pvc pvc-data -n app      # Events cho biết vì sao Pending
```

Muốn PVC bind đúng một PV cụ thể: đặt `spec.volumeName: pv-data` trong PVC, hoặc dùng `selector.matchLabels` khớp label của PV.

## 3. Access mode, reclaim policy, trạng thái

| Access mode | Viết tắt | Ý nghĩa |
|---|---|---|
| ReadWriteOnce | RWO | Đọc ghi bởi **một node** (nhiều pod trên node đó vẫn dùng được) |
| ReadOnlyMany | ROX | Chỉ đọc bởi nhiều node |
| ReadWriteMany | RWX | Đọc ghi bởi nhiều node (NFS, CephFS…) |
| ReadWriteOncePod | RWOP | Đọc ghi bởi **một pod** duy nhất trong cả cluster |

| Reclaim policy | Khi PVC bị xóa |
|---|---|
| Retain | PV giữ nguyên dữ liệu, chuyển sang `Released`, admin tự dọn |
| Delete | Xóa PV và ổ đĩa thật (mặc định của PV tạo động) |
| Recycle | Đã bỏ, không dùng |

Trạng thái PV: `Available` → `Bound` → `Released` (PVC đã xóa) → `Failed`.

PV ở `Released` không tự bind lại. Muốn dùng lại: xóa `spec.claimRef` của PV.

```bash
kubectl patch pv pv-data --type=json -p='[{"op":"remove","path":"/spec/claimRef"}]'
kubectl patch pv pv-data -p '{"spec":{"persistentVolumeReclaimPolicy":"Retain"}}'
```

## 4. StorageClass và dynamic provisioning

StorageClass mô tả "loại" lưu trữ và provisioner sẽ tạo PV tự động khi có PVC.

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: fast
  annotations:
    storageclass.kubernetes.io/is-default-class: "true"
provisioner: rancher.io/local-path        # hoặc ebs.csi.aws.com, pd.csi.storage.gke.io…
reclaimPolicy: Delete
volumeBindingMode: WaitForFirstConsumer   # đợi pod được schedule mới tạo PV (đúng node/zone)
allowVolumeExpansion: true
parameters: {}
```

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: dyn
spec:
  accessModes: ["ReadWriteOnce"]
  storageClassName: fast                  # bỏ trống thì dùng class mặc định
  resources:
    requests:
      storage: 2Gi
```

```bash
kubectl get sc                            # class mặc định có chữ (default)
# Đổi class mặc định
kubectl patch sc standard -p '{"metadata":{"annotations":{"storageclass.kubernetes.io/is-default-class":"false"}}}'
kubectl patch sc fast     -p '{"metadata":{"annotations":{"storageclass.kubernetes.io/is-default-class":"true"}}}'
```

`volumeBindingMode`:
- `Immediate`: tạo PV ngay khi có PVC. Có thể tạo ở zone pod không chạy được.
- `WaitForFirstConsumer`: PVC ở `Pending` cho tới khi có pod dùng nó. **Đây là bình thường**, không phải lỗi.

Lab nhanh: cài [local-path-provisioner](https://github.com/rancher/local-path-provisioner) để có dynamic provisioning trên cluster kubeadm.

## 5. Mở rộng volume

Chỉ được **tăng**, không giảm, và StorageClass phải có `allowVolumeExpansion: true`.

```bash
kubectl patch pvc dyn -p '{"spec":{"resources":{"requests":{"storage":"5Gi"}}}}'
kubectl get pvc dyn -w
kubectl describe pvc dyn | grep -A3 Conditions
```

## 6. StatefulSet và volumeClaimTemplates

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: db
spec:
  serviceName: db                 # headless service
  replicas: 3
  selector:
    matchLabels: { app: db }
  template:
    metadata:
      labels: { app: db }
    spec:
      containers:
      - name: db
        image: postgres:17
        env: [{ name: POSTGRES_PASSWORD, value: example }]
        volumeMounts:
        - name: data
          mountPath: /var/lib/postgresql/data
  volumeClaimTemplates:           # mỗi pod một PVC: data-db-0, data-db-1, data-db-2
  - metadata:
      name: data
    spec:
      accessModes: ["ReadWriteOnce"]
      storageClassName: fast
      resources:
        requests:
          storage: 1Gi
```

Xóa StatefulSet **không** xóa PVC (trừ khi cấu hình `persistentVolumeClaimRetentionPolicy`).

---

## Bài tập thực hành

1. Tạo PV `pv-log` 2Gi, RWX, hostPath `/mnt/log`, reclaim `Retain`, class `manual`. Tạo PVC `pvc-log` 1Gi trong namespace `log` bind vào PV đó. Mount vào pod nginx tại `/var/log/nginx`.
2. Xóa PVC ở bài 1. PV chuyển sang trạng thái gì? Làm cho nó `Available` lại.
3. PVC ở `Pending` mãi. Liệt kê 4 nguyên nhân có thể và cách kiểm tra.
4. Cài local-path-provisioner, đặt nó làm StorageClass mặc định, tạo PVC không ghi `storageClassName` và một pod dùng PVC đó.
5. Tăng dung lượng PVC từ 1Gi lên 2Gi. Nếu bị từ chối thì vì sao?
6. Tạo pod 2 container dùng chung `emptyDir` kiểu bộ nhớ (`medium: Memory`).

<details>
<summary>Gợi ý đáp án</summary>

1. Mục 2, nhớ `storageClassName: manual` ở cả PV và PVC, access mode PVC phải có trong PV.
2. `Released`; xóa `claimRef` như mục 3.
3. Không có PV khớp (dung lượng, access mode, class); class không tồn tại hoặc provisioner không chạy; `WaitForFirstConsumer` chưa có pod; PV có `nodeAffinity` không khớp. Kiểm tra `kubectl describe pvc`.
4. Mục 4.
5. StorageClass thiếu `allowVolumeExpansion: true`, hoặc PV tĩnh không có provisioner hỗ trợ.
6. `emptyDir: { medium: Memory, sizeLimit: 64Mi }`.

</details>

## Tài liệu chính thức

- [Volumes](https://kubernetes.io/docs/concepts/storage/volumes/)
- [Persistent Volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)
- [Storage Classes](https://kubernetes.io/docs/concepts/storage/storage-classes/)
- [Configure a Pod to Use a PersistentVolume](https://kubernetes.io/docs/tasks/configure-pod-container/configure-persistent-volume-storage/)
