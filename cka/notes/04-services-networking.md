# CKA 04 – Services & Networking

**Domain:** Services & Networking (20%) · **Lộ trình:** [Tuần 5](../lo-trinh-cka.md)

Mục tiêu sau bài này:
- Giải thích mô hình mạng Kubernetes và đường đi của một request tới Service.
- Tạo đúng loại Service, debug Service không có endpoint.
- Viết NetworkPolicy ingress/egress.
- Expose ứng dụng bằng Ingress và Gateway API.
- Hiểu và cấu hình CoreDNS.

---

## 1. Mô hình mạng

Ba quy tắc của mạng Kubernetes:
1. Mỗi pod có một IP riêng.
2. Pod nói chuyện được với mọi pod khác (kể cả khác node) **không qua NAT**.
3. Agent trên node (kubelet) nói chuyện được với mọi pod trên node đó.

Ai làm gì:
- **CNI plugin** (Calico, Cilium, Flannel): cấp IP cho pod, nối mạng giữa node. Một số CNI (Calico, Cilium) thực thi **NetworkPolicy**; Flannel thì **không**.
- **kube-proxy**: theo dõi Service và EndpointSlice, viết rule iptables/IPVS/nftables để IP ảo của Service trỏ tới pod. (Cilium có thể thay thế hoàn toàn kube-proxy.)
- **CoreDNS**: phân giải tên Service thành ClusterIP.

```bash
kubectl get pods -o wide                             # IP pod
kubectl cluster-info dump | grep -m1 -E 'cluster-cidr|service-cluster-ip-range'
grep service-cluster-ip-range /etc/kubernetes/manifests/kube-apiserver.yaml
grep cluster-cidr /etc/kubernetes/manifests/kube-controller-manager.yaml
kubectl get cm kube-proxy -n kube-system -o yaml | grep mode
```

## 2. Service

| Type | Truy cập từ | Ghi chú |
|---|---|---|
| ClusterIP (mặc định) | Trong cluster | IP ảo ổn định |
| NodePort | `<IP-node>:<30000–32767>` | Bao gồm cả ClusterIP |
| LoadBalancer | IP ngoài từ cloud/MetalLB | Bao gồm cả NodePort |
| ExternalName | Trả về CNAME | Không có proxy |
| Headless (`clusterIP: None`) | DNS trả thẳng IP pod | Dùng với StatefulSet |

```bash
kubectl expose deploy web --port=80 --target-port=8080 --name=web-svc          # ClusterIP
kubectl expose deploy web --port=80 --type=NodePort --name=web-np
kubectl create service nodeport web --tcp=80:8080 --node-port=30080 --dry-run=client -o yaml       # chọn cổng NodePort
kubectl get svc,endpointslices -l app=web
```

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web
spec:
  type: NodePort
  selector:
    app: web                 # phải khớp label của pod
  ports:
  - name: http
    port: 80                 # cổng của Service
    targetPort: 8080         # cổng container (hoặc tên port)
    nodePort: 30080          # tùy chọn
```

### Endpoints và EndpointSlice

Service có `selector` thì controller tự tạo **EndpointSlice** chứa IP các pod **Ready** khớp selector. API `Endpoints` cũ vẫn còn nhưng đã deprecated, dùng EndpointSlice.

```bash
kubectl get endpointslices -l kubernetes.io/service-name=web
kubectl describe svc web | grep -i endpoints
```

Service không có endpoint? Kiểm tra: selector có khớp label pod không (`kubectl get pods --show-labels`), pod có Ready không (readinessProbe), `targetPort` có đúng cổng app lắng nghe không.

Service không selector: tự tạo EndpointSlice trỏ tới IP bên ngoài (ví dụ một DB ngoài cluster).

## 3. NetworkPolicy

- Mặc định mọi pod nhận/gửi mọi traffic.
- Khi một pod được **chọn** bởi ít nhất một NetworkPolicy có `policyTypes: Ingress`, chỉ traffic được allow mới vào được. Tương tự với Egress.
- Các policy **cộng dồn** (OR), không có rule "deny" riêng.
- Cần CNI hỗ trợ (Calico, Cilium).

### Default deny

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: prod
spec:
  podSelector: {}            # mọi pod trong namespace
  policyTypes: ["Ingress", "Egress"]
```

### Cho frontend gọi backend cổng 8080

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: backend-allow-frontend
  namespace: prod
spec:
  podSelector:
    matchLabels: { app: backend }
  policyTypes: ["Ingress"]
  ingress:
  - from:
    - podSelector:
        matchLabels: { app: frontend }
    ports:
    - protocol: TCP
      port: 8080
```

### Egress kèm DNS

Khi đã default deny egress, nhớ **mở DNS**, nếu không pod không phân giải được tên:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: frontend-egress
  namespace: prod
spec:
  podSelector:
    matchLabels: { app: frontend }
  policyTypes: ["Egress"]
  egress:
  - to:
    - podSelector:
        matchLabels: { app: backend }
    ports:
    - { protocol: TCP, port: 8080 }
  - to:
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: kube-system
      podSelector:
        matchLabels: { k8s-app: kube-dns }
    ports:
    - { protocol: UDP, port: 53 }
    - { protocol: TCP, port: 53 }
```

### Bẫy AND và OR

```yaml
  ingress:
  - from:
    - namespaceSelector: { matchLabels: { team: a } }   # một phần tử có 2 selector
      podSelector:       { matchLabels: { app: web } }  # → AND: pod app=web TRONG namespace team=a
---
  ingress:
  - from:
    - namespaceSelector: { matchLabels: { team: a } }   # hai phần tử
    - podSelector:       { matchLabels: { app: web } }  # → OR: mọi pod ở ns team=a, HOẶC pod app=web cùng namespace
```

Mọi namespace có sẵn label `kubernetes.io/metadata.name=<tên>`, rất tiện để chọn namespace. Ngoài selector còn có `ipBlock` (`cidr`, `except`).

Kiểm tra:

```bash
kubectl run test --rm -it --image=busybox -n prod -l app=frontend -- wget -qO- -T2 http://backend:8080
kubectl run test --rm -it --image=busybox -n prod -- wget -qO- -T2 http://backend:8080   # phải timeout
kubectl describe netpol -n prod
```

## 4. Ingress

Ingress cần **Ingress controller** (ingress-nginx, Traefik, HAProxy, Contour…). Resource Ingress chỉ là luật định tuyến HTTP.

> Lưu ý: dự án **ingress-nginx** của Kubernetes đã ngừng bảo trì từ 3/2026, khuyến nghị chuyển sang Gateway API. Ingress API vẫn là API ổn định và vẫn có trong curriculum, các controller khác vẫn hỗ trợ.

```bash
kubectl create ingress web --class=nginx \
  --rule="shop.example.com/api*=api-svc:80" \
  --rule="shop.example.com/*=web-svc:80" --dry-run=client -o yaml
kubectl get ingressclass
```

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: web
  namespace: shop
spec:
  ingressClassName: nginx
  tls:
  - hosts: ["shop.example.com"]
    secretName: shop-tls          # kubectl create secret tls shop-tls --cert=tls.crt --key=tls.key
  rules:
  - host: shop.example.com
    http:
      paths:
      - path: /api
        pathType: Prefix          # Prefix | Exact | ImplementationSpecific
        backend:
          service:
            name: api-svc
            port: { number: 80 }
      - path: /
        pathType: Prefix
        backend:
          service:
            name: web-svc
            port: { number: 80 }
```

```bash
curl -H "Host: shop.example.com" http://<IP-node>:<nodeport-của-controller>/api
```

## 5. Gateway API

Gateway API là thế hệ sau của Ingress, tách vai trò rõ ràng:

| Resource | Ai quản lý | Vai trò |
|---|---|---|
| GatewayClass | Nhà cung cấp hạ tầng | Loại controller (giống IngressClass) |
| Gateway | Quản trị cluster | Listener: cổng, giao thức, TLS, hostname |
| HTTPRoute (GRPCRoute, TLSRoute…) | Đội ứng dụng | Luật định tuyến tới Service |

Gateway API là CRD, phải cài riêng cùng một implementation (Envoy Gateway, Istio, Cilium, NGINX Gateway Fabric, Traefik, Contour…).

```bash
kubectl get crd | grep gateway.networking.k8s.io
kubectl get gatewayclass
kubectl api-resources --api-group=gateway.networking.k8s.io
```

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: web-gw
  namespace: infra
spec:
  gatewayClassName: eg                 # tên GatewayClass có sẵn
  listeners:
  - name: http
    protocol: HTTP
    port: 80
    allowedRoutes:
      namespaces:
        from: All                      # Same (mặc định) | All | Selector
  - name: https
    protocol: HTTPS
    port: 443
    hostname: "shop.example.com"
    tls:
      mode: Terminate
      certificateRefs:
      - name: shop-tls
    allowedRoutes:
      namespaces: { from: All }
---
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: shop
  namespace: shop
spec:
  parentRefs:
  - name: web-gw
    namespace: infra
    sectionName: http                  # gắn vào listener cụ thể (tùy chọn)
  hostnames: ["shop.example.com"]
  rules:
  - matches:
    - path: { type: PathPrefix, value: /api }
    backendRefs:
    - name: api-v1
      port: 80
      weight: 90                       # chia traffic canary 90/10
    - name: api-v2
      port: 80
      weight: 10
  - matches:
    - headers:
      - name: x-env
        value: beta
    backendRefs:
    - name: web-beta
      port: 80
  - backendRefs:                       # mặc định
    - name: web
      port: 80
```

Một số tính năng hay gặp trong `rules[].filters`: `RequestRedirect` (ví dụ chuyển HTTP sang HTTPS), `URLRewrite`, `RequestHeaderModifier`.

```yaml
  rules:
  - filters:
    - type: RequestRedirect
      requestRedirect:
        scheme: https
        statusCode: 301
```

Kiểm tra trạng thái:

```bash
kubectl get gateway -A                       # cột PROGRAMMED = True, ADDRESS
kubectl describe httproute shop -n shop      # điều kiện Accepted, ResolvedRefs
```

Câu hỏi dạng "chuyển Ingress có sẵn sang Gateway API": đọc Ingress (host, path, TLS secret, backend), viết Gateway với listener tương ứng và HTTPRoute với cùng host/path/backend, rồi kiểm tra bằng `curl`.

## 6. CoreDNS

Tên DNS:

| Đối tượng | Tên |
|---|---|
| Service | `<svc>.<ns>.svc.cluster.local` |
| Pod (theo IP) | `10-244-1-5.<ns>.pod.cluster.local` |
| Pod trong StatefulSet (qua headless svc) | `<pod>.<svc>.<ns>.svc.cluster.local` |

Trong cùng namespace chỉ cần `<svc>`, khác namespace dùng `<svc>.<ns>`.

```bash
kubectl run dns --rm -it --image=busybox:1.36 -- nslookup kubernetes.default
kubectl run dns --rm -it --image=busybox:1.36 -- nslookup web.shop.svc.cluster.local
kubectl exec <pod> -- cat /etc/resolv.conf             # nameserver = ClusterIP của kube-dns

kubectl get deploy coredns -n kube-system
kubectl get svc kube-dns -n kube-system
kubectl get cm coredns -n kube-system -o yaml          # Corefile
```

```
# Corefile (trích)
.:53 {
    errors
    health
    kubernetes cluster.local in-addr.arpa ip6.arpa {
       pods insecure
       fallthrough in-addr.arpa ip6.arpa
    }
    forward . /etc/resolv.conf
    cache 30
    loop
    reload
}
```

Thêm DNS tùy chỉnh, ví dụ chuyển tiếp domain công ty sang DNS riêng:

```
corp.local:53 {
    forward . 10.0.0.53
}
```

Sửa ConfigMap rồi `kubectl rollout restart deploy coredns -n kube-system` (plugin `reload` cũng tự nạp lại sau ít phút).

---

## Bài tập thực hành

1. Deployment `api` lắng nghe cổng 8080. Expose qua Service NodePort cổng 30880, kiểm tra bằng `curl <node-ip>:30880`.
2. Service `broken` không có endpoint. Tìm và sửa nguyên nhân (tự tạo tình huống bằng cách đổi selector).
3. Namespace `secure`: default deny ingress và egress; chỉ cho pod `app=web` nhận traffic cổng 80 từ namespace `frontend`; cho phép DNS.
4. Tạo Ingress cho host `app.local` với `/v1` → `svc-v1`, `/v2` → `svc-v2`.
5. Cài một Gateway API implementation. Tạo Gateway lắng nghe cổng 80 và HTTPRoute chia 80/20 giữa `web-v1` và `web-v2`. Gửi 20 request để kiểm tra.
6. Chuyển Ingress ở bài 4 sang Gateway + HTTPRoute.
7. Từ một pod busybox, phân giải tên service ở namespace khác và tên pod của StatefulSet.
8. Scale CoreDNS về 0 rồi quan sát lỗi trong pod; khôi phục lại.

<details>
<summary>Gợi ý đáp án</summary>

1. `kubectl create service nodeport api --tcp=8080:8080 --node-port=30880` (service tạo kiểu này có selector `app=api`, kiểm tra khớp với label pod).
2. So sánh `kubectl get svc broken -o jsonpath='{.spec.selector}'` với `kubectl get pods --show-labels`.
3. Ba policy: default-deny-all; allow ingress `namespaceSelector kubernetes.io/metadata.name=frontend` cổng 80 cho `app=web`; allow egress UDP/TCP 53 tới kube-dns.
4. `kubectl create ingress app --rule="app.local/v1*=svc-v1:80" --rule="app.local/v2*=svc-v2:80"`.
5. Mục 5, dùng `weight`. `for i in $(seq 20); do curl -s http://<gw-ip>/; done | sort | uniq -c`.
6. Mỗi path trở thành một `rules[].matches` có `PathPrefix`.
7. `nslookup svc.ns`, `nslookup db-0.db.ns.svc.cluster.local`.
8. `kubectl scale deploy coredns -n kube-system --replicas=0` → `nslookup` báo timeout; scale lại 2.

</details>

## Tài liệu chính thức

- [Cluster Networking](https://kubernetes.io/docs/concepts/cluster-administration/networking/)
- [Service](https://kubernetes.io/docs/concepts/services-networking/service/)
- [Network Policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/)
- [Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/)
- [Gateway API](https://kubernetes.io/docs/concepts/services-networking/gateway/), [gateway-api.sigs.k8s.io](https://gateway-api.sigs.k8s.io/)
- [DNS for Services and Pods](https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/)
