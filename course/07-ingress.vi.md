# 7. Ingress — một cửa chính cho nhiều service

**Mục tiêu:** Sau module này, bạn **không còn mở NodePort cho từng service** hoặc **tốn tiền LoadBalancer** cho mỗi app. Bạn hiểu **Ingress resource** (mô tả routing rule) khác **Ingress controller** (thực hiện routing) ra sao. Bạn cài được nginx-ingress trên OrbStack, viết Ingress route traffic theo **host** và **path**, bật TLS với Secret, và debug khi route sai bằng `kubectl describe ingress` + log controller.

## 🤔 Các từ cần biết trước

| Từ | Nghĩa (plain language) |
| --- | --- |
| **Ingress** | Resource K8s mô tả **routing HTTP/HTTPS từ ngoài vào trong**. Giống rules trong nginx config nhưng là YAML. |
| **Ingress controller** | **Phần mềm thật** đọc Ingress resource và thực hiện routing. Các loại: nginx-ingress, Traefik, HAProxy, Contour, AWS ALB, GCE. |
| **IngressClass** | Resource tag "Ingress này dùng controller nào". Khi có nhiều controller song song. |
| **Host-based routing** | Route theo `Host:` header: `app.supermomos.com` → service A; `api.supermomos.com` → service B. |
| **Path-based routing** | Route theo URL path: `/` → frontend; `/api` → backend; `/metrics` → prometheus. |
| **pathType** | Cách match path: `Prefix` (bắt đầu bằng), `Exact` (khớp hệt), `ImplementationSpecific` (tuỳ controller — thường regex). |
| **Rewrite** | Controller biến đổi path trước khi forward. Ví dụ `/api/users` → forward `/users` tới service backend. |
| **Annotation** | Metadata gắn thêm vào Ingress. Controller đọc để config nâng cao (rate limit, auth, rewrite). |
| **TLS termination** | Ingress nhận HTTPS từ client, decode bằng cert, forward HTTP plain xuống service. Service không cần biết TLS. |
| **cert-manager** | Operator tự xin + renew cert Let's Encrypt. Rất phổ biến. |
| **LoadBalancer type Service** | Service type `LoadBalancer` → cloud cấp 1 IP public. Ingress controller thường expose qua Service kiểu này. |

## 🔥 Vấn đề — NodePort xấu, LoadBalancer đắt

Trong [Module 04 — Service & DNS](04-service-va-dns.vi.md) bạn đã học:
- **ClusterIP**: service internal, chỉ truy cập trong cluster.
- **NodePort**: mỗi service mở 1 **port random** (30000-32767) trên **mọi node**. Truy cập `<node-ip>:<nodePort>`.
- **LoadBalancer**: cloud cấp 1 IP public, forward về Service. Mỗi Service = mỗi IP.

Giờ team Supermomos có 10 service user-facing: `www`, `api`, `admin`, `blog`, `shop`, `events`, `auth`, `cdn`, `webhook`, `grafana`.

**Với NodePort**:
- URL user thấy: `https://event.supermomos.com:31542` ← port ugly. User không nhớ.
- 10 service = 10 port khác nhau. Documentation? Bảo trì?

**Với LoadBalancer**:
- 10 service = 10 cloud LB. AWS NLB $20/tháng/cái = $200/tháng chỉ cho LB.
- 10 IP public → 10 DNS record → SSL cert mỗi domain.

**🎬 Scenario — "User nhập URL, 404 vì sai port"**

**WHO**: Supermomos customer, manager Chen ở Singapore  
**WHAT**: Vào `supermomos.com/events` để book sự kiện  
**WHEN**: 11h đêm thứ 6, flash sale

Chen gõ URL, trang trắng 502. Email support screenshot. CS reply: *"Bạn đến `supermomos.com:31542/events` nhé."* Chen: *"WHAT PORT?"* → Churn. Không ai dùng URL có port lạ.

**Giải pháp**: **Ingress** — 1 cửa chính duy nhất (`https://supermomos.com`), bên trong routing dựa trên host + path tới nhiều service. User chỉ thấy URL sạch.

## 🏢 Analogy — lễ tân toà nhà

> [!IMPORTANT]
> **Ingress = lễ tân toà nhà Supermomos**
>
> Toà nhà có 10 công ty thuê (10 service). Bên ngoài chỉ có 1 cửa chính, 1 địa chỉ. Khách đến quầy lễ tân:
> - "Tôi gặp bộ phận Event Booking" → lễ tân chỉ phòng 304.
> - "Tôi là reporter, phỏng vấn CEO" → lễ tân chỉ phòng 801.
> - "Tôi submit CV" → lễ tân chỉ hòm thư ngoài sảnh.
>
> Lễ tân **không phải** là công ty nào — là người **điều hướng khách** dựa trên câu hỏi. Khách nào gõ sai tên bộ phận → lễ tân báo "không có".
>
> **Ingress resource** = **bảng hướng dẫn trên quầy lễ tân** (rules).
> **Ingress controller** = **lễ tân thật sự** (nginx-ingress, Traefik — người làm việc).
> **IngressClass** = **nếu có 2 toà nhà cùng khu**, bảng này cho toà nào.

```mermaid
flowchart LR
    U[User browser<br/>HTTP/HTTPS]
    LB[(LoadBalancer<br/>1 IP public)]
    IC[Ingress Controller<br/>nginx-ingress Pod]
    S1[Service<br/>frontend]
    S2[Service<br/>backend]
    S3[Service<br/>admin]
    P1[Pods frontend]
    P2[Pods backend]
    P3[Pods admin]

    U -->|supermomos.com| LB
    LB --> IC
    IC -->|/ Prefix| S1
    IC -->|/api Prefix| S2
    IC -->|admin.supermomos.com| S3
    S1 --> P1
    S2 --> P2
    S3 --> P3

    style LB fill:#d1ecf1,stroke:#0c5460,color:#000
    style IC fill:#fff3cd,stroke:#856404,color:#000
    style S1 fill:#d4edda,stroke:#155724,color:#000
    style S2 fill:#d4edda,stroke:#155724,color:#000
    style S3 fill:#d4edda,stroke:#155724,color:#000
```

1 IP public + 1 cert (wildcard) + N service → N Ingress rules. Giảm chi phí, tăng trải nghiệm.

## 🔌 Ingress resource vs Ingress controller — phân biệt kỹ

Đây là **câu hỏi #1** gây nhầm lẫn khi học Ingress.

| | Ingress resource | Ingress controller |
|---|---|---|
| **Là gì** | 1 YAML object trong K8s (giống Deployment, Service) | 1 phần mềm thật chạy như Pod trong cluster |
| **Tạo bằng** | `kubectl apply -f ingress.yaml` | Cài qua Helm, manifest, hoặc built-in cloud |
| **Chỉ tạo Ingress resource** | Không có gì xảy ra. Không có controller để đọc. | — |
| **Chỉ cài controller** | Không có routing (không có rule nào) | — |
| **Cần cả 2** | ✅ Ingress rule + controller = routing hoạt động | ✅ |

> [!NOTE]
> **Khác biệt với Deployment, Service**: Deployment và Service có **controller built-in** trong K8s core (Deployment controller, Endpoint controller). Bạn apply YAML là có hiệu lực ngay.
>
> **Ingress không có controller built-in**. Bạn PHẢI cài controller riêng. Nếu không, `kubectl apply -f ingress.yaml` thành công nhưng traffic không đi đâu cả.

### Các controller phổ biến

| Controller | Ưu điểm | Dùng khi |
|---|---|---|
| **nginx-ingress** (ingress-nginx, k8s official) | Phổ biến nhất, nhiều feature, nhiều annotation | Default an toàn, đa số team |
| **Traefik** | Simple config, native CRD, dashboard | Thích YAML ngắn gọn |
| **HAProxy Ingress** | Performance cao, enterprise features | High load |
| **Contour** | Dựa Envoy, L7 modern features | Cần fine-grained routing |
| **AWS Load Balancer Controller** | ALB native AWS | EKS, muốn ALB cloud-native |
| **GCE Ingress** | GCP Load Balancer | GKE |

Trong module này dùng **nginx-ingress** — chuẩn ngành.

## 🚀 Cài nginx-ingress trên OrbStack

OrbStack không cài sẵn. Cài qua Helm.

```bash
# bước 1: cài Helm nếu chưa
brew install helm

# bước 2: add repo ingress-nginx
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo update

# bước 3: install controller vào namespace riêng
helm install ingress-nginx ingress-nginx/ingress-nginx \
  --namespace ingress-nginx \
  --create-namespace \
  --set controller.service.type=LoadBalancer
# NOTES:
# The ingress-nginx controller has been installed.
# ...

# bước 4: đợi Pod ready
kubectl get pods -n ingress-nginx
# NAME                                        READY   STATUS    RESTARTS   AGE
# ingress-nginx-controller-7d8f4d8f6-abc12    1/1     Running   0          45s

# bước 5: xem IP được cấp (OrbStack cấp LoadBalancer IP ngay)
kubectl get svc -n ingress-nginx
# NAME                                 TYPE           CLUSTER-IP      EXTERNAL-IP     PORT(S)
# ingress-nginx-controller             LoadBalancer   10.43.xxx.yyy   198.19.249.3    80:30xxx/TCP,443:30yyy/TCP
# ingress-nginx-controller-admission   ClusterIP      10.43.zzz.www   <none>          443/TCP
```

Giải thích:
- `helm` = package manager cho K8s. Cài cả bộ Deployment + Service + ClusterRole + ConfigMap chỉ 1 lệnh.
- `--set controller.service.type=LoadBalancer` = controller expose qua Service kiểu LoadBalancer. OrbStack sẽ cấp IP (`198.19.x.x` trong subnet OrbStack).
- `EXTERNAL-IP` = IP ta sẽ dùng để gọi service.

> [!TIP]
> Trên cloud (EKS/GKE/AKS), `type: LoadBalancer` tạo **cloud LB thật** (AWS NLB/ALB, GCP Forwarding Rule). Tốn tiền nhưng cho IP public thật + SSL offload.

## 📝 Ingress YAML — anatomy đầy đủ

```yaml
apiVersion: networking.k8s.io/v1      # API group networking.k8s.io, v1
kind: Ingress
metadata:
  name: supermomos-routes             # tên Ingress
  annotations:                        # annotation cho controller cụ thể
    nginx.ingress.kubernetes.io/rewrite-target: /   # xem phần Rewrite bên dưới
spec:
  ingressClassName: nginx             # chọn controller 'nginx' (xem IngressClass)
  tls:                                # nếu bật HTTPS
  - hosts:
    - supermomos.local                # hostname cần cert
    secretName: supermomos-tls        # Secret kubernetes.io/tls chứa cert
  rules:                              # rule routing
  - host: supermomos.local            # route theo host (header Host:)
    http:
      paths:
      - path: /                       # match path
        pathType: Prefix              # Prefix / Exact / ImplementationSpecific
        backend:
          service:
            name: frontend            # tên Service trong cùng namespace
            port:
              number: 80              # port của Service
      - path: /api
        pathType: Prefix
        backend:
          service:
            name: backend
            port:
              number: 8080
  - host: admin.supermomos.local      # host khác → service khác
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: admin-ui
            port:
              number: 80
```

Giải thích theo block:
- `apiVersion` + `kind`: Ingress ở group `networking.k8s.io/v1` (từ K8s 1.19+). Cũ hơn: `extensions/v1beta1` — deprecated.
- `annotations`: metadata riêng cho controller. Mỗi controller có bộ annotation riêng — xem doc nginx-ingress, Traefik.
- `ingressClassName`: tag "controller nào xử lý". Cluster có thể có nhiều controller song song (nginx + traefik), rule chọn qua đây.
- `tls`: khai báo cert cho HTTPS. Phải có Secret type `kubernetes.io/tls` trong cùng namespace.
- `rules`: mảng — mỗi phần tử là 1 `host`. Trong `host` có `paths` (nhiều path).
- `pathType`:
  - `Prefix`: match nếu path bắt đầu bằng string. `/api` match `/api`, `/api/`, `/api/users`.
  - `Exact`: match hệt. `/api` chỉ match `/api`, không match `/api/`.
  - `ImplementationSpecific`: controller quyết. Nginx thường treat như regex.

## 🎯 pathType quirks — đọc kỹ

Đây là chỗ hay gây 404 vô duyên:

| Rule | URL | `Prefix` match? | `Exact` match? |
|---|---|---|---|
| `/api` | `/api` | ✅ | ✅ |
| `/api` | `/api/` | ✅ | ❌ |
| `/api` | `/api/users` | ✅ | ❌ |
| `/api` | `/apis` | ❌ (chỉ match path segment) | ❌ |
| `/` | `/` | ✅ | ✅ |
| `/` | `/anything` | ✅ (prefix / bắt cả) | ❌ |

> [!IMPORTANT]
> `Prefix` match **theo segment**, không phải string prefix thường. `/api` match `/api/users` (segment `/api` + tiếp theo), nhưng KHÔNG match `/apis` (segment khác).

## ✂️ Rewrite — khi app backend không biết prefix

**🎬 Scenario — "Monorepo backend route 404 sau khi migrate sang Ingress"**

**WHO**: Backend team Supermomos  
**WHAT**: Service `backend` được port sau NodePort 31000 → đưa sau Ingress với path `/api/*`  
**WHEN**: Thứ Năm 2h chiều, right after deploy

Backend code có route `GET /users`, `POST /orders`. Hôm nay team expose qua Ingress `/api(.*)` → forward tới `backend:8080`. Mobile app gọi `GET https://supermomos.local/api/users`. Backend thấy path tới nó là `/api/users` → 404 (route handler expect `/users`). Mobile app crash cho 100k user active. Team debug 20 phút → phát hiện: Ingress forward **nguyên path** (bao gồm `/api`). Fix: thêm `rewrite-target: /$2` + regex `/api(/|$)(.*)`. Deploy. 15 phút sau, mobile ổn định.

Bài học: khi migrate URL layer, luôn verify "backend thấy path gì" bằng echo-server hoặc log.



Scenario: `backend` service expect request `/users`, `/orders` (bare path, không prefix). Nhưng Ingress route `/api/*` vào. Nếu forward nguyên vẹn, backend thấy `/api/users` → 404.

Giải pháp: **rewrite-target**. Nginx-ingress annotation:

```yaml
metadata:
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /$2    # $2 = group thứ 2 của regex
spec:
  rules:
  - host: supermomos.local
    http:
      paths:
      - path: /api(/|$)(.*)           # regex: /api hoặc /api/XYZ; $2 = XYZ
        pathType: ImplementationSpecific
        backend:
          service:
            name: backend
            port: {number: 8080}
```

Giải thích regex `/api(/|$)(.*)`:
- `/api` = literal prefix.
- `(/|$)` = group 1: hoặc `/` (còn path tiếp), hoặc `$` (hết path).
- `(.*)` = group 2: phần còn lại.
- Rewrite `/$2` → forward `/` + group 2.

Ví dụ:
- Client gõ `/api` → group 2 = `` → forward `/`.
- Client gõ `/api/users/123` → group 2 = `users/123` → forward `/users/123`.

> [!TIP]
> `pathType: ImplementationSpecific` để báo K8s "controller tự interpret path" — nginx-ingress sẽ treat là regex. Nếu dùng `Prefix` strict + rewrite, có thể lệch.

## 🔒 TLS — HTTPS trong 3 phút

### Bước 1 — Tạo Secret TLS

Có 2 cách lấy cert:
- **Self-signed** (dev, lab): `openssl` tạo.
- **Let's Encrypt** (prod): cert-manager tự xin.

Cho lab, tạo self-signed:

```bash
# tạo cert cho supermomos.local
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout tls.key -out tls.crt \
  -subj "/CN=supermomos.local/O=supermomos.local"

# tạo Secret
kubectl create secret tls supermomos-tls \
  --cert=tls.crt --key=tls.key
# secret/supermomos-tls created
```

### Bước 2 — Reference Secret trong Ingress

```yaml
spec:
  tls:
  - hosts:
    - supermomos.local
    secretName: supermomos-tls
```

Khi request HTTPS vào `supermomos.local`, nginx-ingress serve cert này, decrypt, forward HTTP plain xuống backend. Backend không cần biết TLS — đơn giản cho app.

### Bước 3 — Production với cert-manager

Cài [cert-manager](https://cert-manager.io/):

```bash
helm repo add jetstack https://charts.jetstack.io
helm install cert-manager jetstack/cert-manager \
  -n cert-manager --create-namespace \
  --set crds.enabled=true
```

Tạo `ClusterIssuer` Let's Encrypt:

```yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-prod
spec:
  acme:
    server: https://acme-v02.api.letsencrypt.org/directory
    email: team@supermomos.com
    privateKeySecretRef:
      name: letsencrypt-prod-key
    solvers:
    - http01:
        ingress:
          class: nginx
```

Ingress với annotation:

```yaml
metadata:
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt-prod
spec:
  tls:
  - hosts: [app.supermomos.com]
    secretName: app-supermomos-com-tls      # cert-manager TỰ tạo secret này
```

cert-manager thấy Ingress, thấy annotation → tự submit challenge HTTP-01 lên Let's Encrypt → tạo cert → lưu Secret. Renew tự động 60 ngày trước khi hết hạn.

> [!NOTE]
> Trong lab OrbStack không public internet → không challenge HTTP-01 được. Dùng self-signed cho lab, cert-manager cho prod.

## 🧪 Lab chaos — "2 service, 1 cửa, 4 pha debug"

Bối cảnh: Bạn setup đơn giản Supermomos clone. 1 `frontend` (nginx trả trang chủ), 1 `backend` (echo request). Muốn `supermomos.local/` → frontend, `supermomos.local/api` → backend. Ingress hoá ra gãy ở 4 chỗ khác nhau.

### Setup

```bash
mkdir -p ~/k8s-lab-07 && cd ~/k8s-lab-07
kubectl create namespace lab07
kubectl config set-context --current --namespace=lab07

# đảm bảo nginx-ingress đã cài
kubectl get pods -n ingress-nginx
# ingress-nginx-controller-xxx   1/1   Running
```

Tạo 2 Deployment + Service. File `apps.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata: {name: frontend}
spec:
  replicas: 2
  selector: {matchLabels: {app: frontend}}
  template:
    metadata: {labels: {app: frontend}}
    spec:
      containers:
      - name: web
        image: nginx:alpine
        ports: [{containerPort: 80}]
---
apiVersion: v1
kind: Service
metadata: {name: frontend}
spec:
  selector: {app: frontend}
  ports: [{port: 80, targetPort: 80}]
---
apiVersion: apps/v1
kind: Deployment
metadata: {name: backend}
spec:
  replicas: 2
  selector: {matchLabels: {app: backend}}
  template:
    metadata: {labels: {app: backend}}
    spec:
      containers:
      - name: echo
        image: ealen/echo-server:latest    # echo-server trả JSON request (path, headers)
        ports: [{containerPort: 80}]
---
apiVersion: v1
kind: Service
metadata: {name: backend}
spec:
  selector: {app: backend}
  ports: [{port: 8080, targetPort: 80}]    # Service port 8080 → container 80
```

```bash
kubectl apply -f apps.yaml
# deployment.apps/frontend created
# service/frontend created
# deployment.apps/backend created
# service/backend created

kubectl get svc,pods
# đợi tất cả Pod Running
```

Lấy IP Ingress controller:

```bash
INGRESS_IP=$(kubectl get svc -n ingress-nginx ingress-nginx-controller -o jsonpath='{.status.loadBalancer.ingress[0].ip}')
echo "INGRESS_IP=$INGRESS_IP"
# INGRESS_IP=198.19.249.3
```

Thêm vào `/etc/hosts` (để `supermomos.local` resolve vào IP Ingress):

```bash
echo "$INGRESS_IP supermomos.local admin.supermomos.local" | sudo tee -a /etc/hosts
```

### Act 1 — "Ingress apply ok, nhưng curl trả 404"

Tạo `ingress-v1.yaml` — **cố ý thiếu `ingressClassName`**:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: supermomos
spec:
  # ingressClassName: nginx    ← CỐ Ý COMMENT
  rules:
  - host: supermomos.local
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: frontend
            port: {number: 80}
      - path: /api
        pathType: Prefix
        backend:
          service:
            name: backend
            port: {number: 8080}
```

```bash
kubectl apply -f ingress-v1.yaml
# ingress.networking.k8s.io/supermomos created

kubectl get ingress
# NAME         CLASS    HOSTS               ADDRESS   PORTS   AGE
# supermomos   <none>   supermomos.local              80      5s
```

`CLASS <none>` và `ADDRESS` trống → chưa có controller claim Ingress này.

Thử curl:

```bash
curl -s -o /dev/null -w "%{http_code}\n" http://supermomos.local/
# 404
```

🚑 **Cứu hỏa moment**: Ingress không có class → nginx-ingress không biết nó phải xử lý. Kiểm tra:

```bash
kubectl describe ingress supermomos
# Name:             supermomos
# Ingress Class:    <none>    ← vấn đề
# ...
# Events:           <none>    ← không event từ controller
```

Và log controller:

```bash
kubectl logs -n ingress-nginx -l app.kubernetes.io/name=ingress-nginx --tail=20
# (không thấy mention supermomos)
```

**Fix**: thêm `ingressClassName: nginx` (hoặc set default class).

```bash
kubectl patch ingress supermomos --type=merge -p '{"spec":{"ingressClassName":"nginx"}}'
# ingress.networking.k8s.io/supermomos patched

kubectl get ingress
# NAME         CLASS   HOSTS               ADDRESS         PORTS   AGE
# supermomos   nginx   supermomos.local    198.19.249.3    80      30s
```

`CLASS nginx` + `ADDRESS` có IP → controller claim. Thử curl:

```bash
curl -s http://supermomos.local/ | head -3
# <!DOCTYPE html>
# <html>
# <head>

curl -s http://supermomos.local/api | head -20
# {"host":{"hostname":"supermomos.local","ip":"..."},"path":"/api",...}
```

**Bài học Act 1**: `ingressClassName` bắt buộc khi cluster có nhiều class hoặc không có default. `kubectl describe ingress` + `kubectl logs` của controller là 2 chỗ đầu tiên debug.

### Act 2 — "Thêm rewrite, route gãy mà backend báo 404 ngay"

Giờ bạn muốn backend **không** thấy prefix `/api`. Service `backend` chỉ hiểu path bare (`/users`, `/orders`). Tạo `ingress-v2.yaml`:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: supermomos
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /       # CỐ Ý SAI: rewrite về "/" mất phần còn lại
spec:
  ingressClassName: nginx
  rules:
  - host: supermomos.local
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service: {name: frontend, port: {number: 80}}
      - path: /api
        pathType: Prefix
        backend:
          service: {name: backend, port: {number: 8080}}
```

```bash
kubectl apply -f ingress-v2.yaml

curl -s http://supermomos.local/api/users | head -20
# {"host":...,"path":"/","method":"GET",...}
#                          ^^^ path forward là "/", KHÔNG phải "/users"
```

🚑 **Cứu hỏa moment**: Backend thấy path `/` mà không phải `/users`. Rewrite xoá cả phần còn lại. Nếu backend có route `GET /users/:id` → 404.

**Fix**: dùng regex capture group:

```yaml
    nginx.ingress.kubernetes.io/rewrite-target: /$2       # $2 = phần sau /api
  ...
      - path: /api(/|$)(.*)                                # regex với 2 capture group
        pathType: ImplementationSpecific
```

```bash
kubectl apply -f ingress-v2.yaml

curl -s http://supermomos.local/api/users | head -20
# {"host":...,"path":"/users",...}                         ← đúng!

curl -s http://supermomos.local/api/orders/42 | head -20
# {"host":...,"path":"/orders/42",...}                     ← đúng
```

**Bài học Act 2**: Rewrite nginx-ingress dùng regex capture group `$N`. Path phải là `ImplementationSpecific` để controller treat regex. Luôn test với URL có params.

### Act 3 — "Thêm host thứ 2, DNS resolve nhưng vẫn 404"

Yêu cầu: `admin.supermomos.local` → service `admin-ui` (chưa tồn tại — tạo nhanh).

```yaml
# admin-app.yaml
apiVersion: apps/v1
kind: Deployment
metadata: {name: admin-ui}
spec:
  replicas: 1
  selector: {matchLabels: {app: admin-ui}}
  template:
    metadata: {labels: {app: admin-ui}}
    spec:
      containers:
      - name: web
        image: nginxdemos/hello:plain-text    # trả text ngắn "Server address..."
        ports: [{containerPort: 80}]
---
apiVersion: v1
kind: Service
metadata: {name: admin-ui}
spec:
  selector: {app: admin-ui}
  ports: [{port: 80, targetPort: 80}]
```

```bash
kubectl apply -f admin-app.yaml
```

Update Ingress — `ingress-v3.yaml`:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: supermomos
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /$2
spec:
  ingressClassName: nginx
  rules:
  - host: supermomos.local
    http:
      paths:
      - path: /
        pathType: Prefix
        backend: {service: {name: frontend, port: {number: 80}}}
      - path: /api(/|$)(.*)
        pathType: ImplementationSpecific
        backend: {service: {name: backend, port: {number: 8080}}}
  - host: admin.supermomos.local
    http:
      paths:
      - path: /
        pathType: Prefix
        backend: {service: {name: admin-ui, port: {number: 80}}}
```

```bash
kubectl apply -f ingress-v3.yaml

curl -s http://admin.supermomos.local/
# 404 Not Found              ← ??
```

🚑 **Cứu hỏa moment**: DNS đã map `admin.supermomos.local` vào IP Ingress rồi (ta thêm `/etc/hosts` lúc setup — kiểm tra lại). Ingress rule đã có. Nhưng 404.

**Chẩn đoán**:

```bash
# verify DNS
getent hosts admin.supermomos.local
# 198.19.249.3    admin.supermomos.local    ← OK

# verify ingress thấy rule
kubectl get ingress -o yaml | grep -A2 admin
# ...
# - host: admin.supermomos.local
#   http:
#     paths:

# check annotation áp dụng global cho mọi rule!
kubectl describe ingress supermomos | grep -A3 Annotations
# Annotations:  nginx.ingress.kubernetes.io/rewrite-target: /$2
```

Vấn đề: annotation `rewrite-target: /$2` áp dụng **global** cho mọi path trong Ingress. Path `/` của admin không có capture group → `$2` rỗng → rewrite về `/` nhưng cũng có thể gây lỗi.

Kiểm tra log:

```bash
kubectl logs -n ingress-nginx -l app.kubernetes.io/name=ingress-nginx --tail=20
# ... reload error: rewrite ...
```

**Fix**: tách thành **2 Ingress resource**, 1 có rewrite, 1 không.

`ingress-public.yaml`:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: supermomos-public
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /$2
spec:
  ingressClassName: nginx
  rules:
  - host: supermomos.local
    http:
      paths:
      - path: /api(/|$)(.*)
        pathType: ImplementationSpecific
        backend: {service: {name: backend, port: {number: 8080}}}
      - path: /()(.*)                              # dummy capture để annotation apply đúng
        pathType: ImplementationSpecific
        backend: {service: {name: frontend, port: {number: 80}}}
```

`ingress-admin.yaml`:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: supermomos-admin
  # KHÔNG có rewrite annotation
spec:
  ingressClassName: nginx
  rules:
  - host: admin.supermomos.local
    http:
      paths:
      - path: /
        pathType: Prefix
        backend: {service: {name: admin-ui, port: {number: 80}}}
```

```bash
kubectl delete ingress supermomos
kubectl apply -f ingress-public.yaml -f ingress-admin.yaml

curl -s http://admin.supermomos.local/
# Server address: 10.42.x.x:80
# Server name: admin-ui-xxx
# Date: ...

curl -s http://supermomos.local/api/orders/42 | head -5
# {"host":...,"path":"/orders/42",...}

curl -s http://supermomos.local/ | head -3
# <!DOCTYPE html>...
```

**Bài học Act 3**: Annotation áp dụng toàn Ingress. Khi rule phức tạp/khác biệt, **tách Ingress** là pattern sạch nhất. 1 cluster có thể có nhiều Ingress cùng gắn 1 controller.

### Act 4 — "Backend service bị xoá, Ingress vẫn có rule → 503"

Giờ giả lập disaster: backend down.

```bash
kubectl delete deployment backend
# deployment.apps "backend" deleted (nhưng Service backend còn)

curl -s http://supermomos.local/api/users -w "\nHTTP: %{http_code}\n"
# HTTP: 503
```

Nginx-ingress trả 503 vì Service `backend` không có endpoint (Deployment xoá → Pod xoá → Service endpoint rỗng).

🚑 **Cứu hỏa moment**: Debug step-by-step:

```bash
# 1. kiểm tra Service có endpoint không
kubectl get endpoints backend
# NAME      ENDPOINTS   AGE
# backend   <none>      10m         ← không có endpoint

# 2. Pod đang có không
kubectl get pods -l app=backend
# (không có Pod nào)

# 3. kiểm tra log ingress-nginx
kubectl logs -n ingress-nginx -l app.kubernetes.io/name=ingress-nginx --tail=20
# ... [error] no servers available for upstream "lab07-backend-8080"
```

**Fix**: recreate backend.

```bash
kubectl apply -f apps.yaml      # file có Deployment backend
kubectl get endpoints backend
# backend   10.42.x.a:80,10.42.x.b:80   30s     ← có endpoint trở lại

curl -s http://supermomos.local/api/users | head -5
# {"host":...,"path":"/users",...}
```

**Bài học Act 4**: Ingress 503 thường = backend Service rỗng endpoint. Luôn check `kubectl get endpoints <service>`. Nếu rỗng → Service/Deployment có vấn đề, không phải Ingress.

### Act 5 — Bonus: TLS tại chỗ

```bash
# tạo cert self-signed
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout tls.key -out tls.crt \
  -subj "/CN=supermomos.local/O=supermomos.local"

# tạo Secret
kubectl create secret tls supermomos-tls --cert=tls.crt --key=tls.key

# update Ingress public để bật TLS
kubectl patch ingress supermomos-public --type=merge -p '
spec:
  tls:
  - hosts: [supermomos.local]
    secretName: supermomos-tls
'
# ingress.networking.k8s.io/supermomos-public patched

# test HTTPS (skip verify vì self-signed)
curl -sk https://supermomos.local/ | head -3
# <!DOCTYPE html>...

curl -sk https://supermomos.local/api/orders | head -5
# {"host":...}
```

Trình duyệt sẽ warning "not trusted" (vì self-signed) — click Advanced → Proceed. Prod dùng cert-manager + Let's Encrypt.

### Act 6 — Dọn

```bash
kubectl delete namespace lab07
# hết Deployment, Service, Ingress, Secret bên trong

# xoá /etc/hosts entry
sudo sed -i.bak '/supermomos.local/d' /etc/hosts
```

### Tóm tắt lab

| Act | Việc | Bài học |
| :---: | --- | --- |
| 1 | Ingress thiếu `ingressClassName` → 404 | Phải set class, hoặc có default class |
| 2 | Rewrite `/` làm mất path phần sau | Dùng regex capture + `$N` cho dynamic rewrite |
| 3 | Annotation apply global → host không rewrite bị gãy | Tách Ingress riêng theo rule |
| 4 | Backend Deployment xoá → 503 | Check `endpoints <svc>` trước khi blame Ingress |
| 5 | Bật TLS self-signed | Secret `kubernetes.io/tls` + ingress.spec.tls |

## 📋 Bảng cheat — debug Ingress

| Triệu chứng | Lệnh đầu tiên | Thường fix |
|---|---|---|
| 404 Not Found từ nginx | `kubectl describe ingress <name>` | Thiếu `ingressClassName`, host/path sai |
| 502 Bad Gateway | `kubectl get endpoints <svc>` | Backend Pod chết hoặc port sai |
| 503 Service Unavailable | `kubectl get pods -l <selector>` | Backend Deployment chưa Ready |
| HTTPS lỗi cert | `kubectl get secret <tls-secret>` | Secret không tồn tại / wrong type |
| Rewrite không đúng | `kubectl logs -n ingress-nginx ...` | Regex / capture group sai |
| Nhiều Ingress đụng nhau | `kubectl get ingress -A` | Xem tất cả, tìm host/path duplicate |

## ✅ Check — sẵn sàng cho Module 08?

- [ ] Giải thích được **Ingress resource** khác **Ingress controller** ra sao bằng analogy "bảng hướng dẫn" vs "lễ tân".
- [ ] Cài được nginx-ingress trên OrbStack bằng Helm.
- [ ] Viết được Ingress với host-based + path-based routing.
- [ ] Hiểu `pathType: Prefix` match theo segment (không phải string prefix).
- [ ] Biết `rewrite-target` dùng khi backend không muốn thấy prefix, và cần regex capture group.
- [ ] Cấu hình được TLS bằng Secret `kubernetes.io/tls`.
- [ ] Biết thứ tự debug: `describe ingress` → `get endpoints` → `logs controller`.
- [ ] Hiểu annotation là **controller-specific** (nginx có bộ khác Traefik có bộ khác).

## 📚 Đọc thêm

- [Kubernetes.io — Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/) — doc chính thức.
- [ingress-nginx annotations](https://kubernetes.github.io/ingress-nginx/user-guide/nginx-configuration/annotations/) — bộ annotation đầy đủ.
- [cert-manager](https://cert-manager.io/docs/) — tự xin Let's Encrypt cho Ingress.
- [Traefik Ingress](https://doc.traefik.io/traefik/providers/kubernetes-ingress/) — nếu thích alternative.
- [Gateway API](https://gateway-api.sigs.k8s.io/) — chuẩn "next-gen" thay Ingress (K8s 1.30+). Học sau khi vững Ingress.

---

**Tiếp theo:** [Module 08 — Probe (liveness, readiness, startup)](08-probe.vi.md)
