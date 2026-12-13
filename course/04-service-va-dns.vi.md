# 4. Service & DNS — Địa chỉ ổn định cho Pod lưu động

**Mục tiêu:** Sau module này, bạn **giải được bài toán "Pod IP thay đổi liên tục, làm sao client tìm?"** bằng Service, viết được Service YAML cho các type `ClusterIP`, `NodePort`, `Headless`, hiểu **DNS trong cluster** (`<service>.<namespace>.svc.cluster.local`), gỡ được lỗi "Service có nhưng endpoints trống" (selector-label mismatch — lỗi phổ biến nhất của beginner), và phân biệt được `port` vs `targetPort` — chỗ rối nhất trong Service.

Module này là **module cuối Phase 1**. Sau Module 04, bạn có thể deploy nguyên 1 web service (Deployment + Service + DNS) từ 0 — giống như ở docker-lab bạn có thể dùng Compose.

Prerequisite: [Module 02](02-pod-dau-tien.vi.md) (Pod) + [Module 03](03-deployment.vi.md) (Deployment). Verify cluster chạy (`kubectl get nodes`) trước khi bắt đầu.

## 🤔 Các từ cần biết trước

| Từ | Nghĩa (plain language) |
| --- | --- |
| **Service** | Resource K8s tạo "địa chỉ ổn định" đại diện cho 1 nhóm Pod. Client gọi Service, Service route tới 1 Pod bất kỳ trong nhóm. |
| **ClusterIP** | Type Service mặc định. IP ảo chỉ reach được **trong cluster**. |
| **NodePort** | Type Service mở 1 port trên **mọi node**, forward vào Service. Reach từ ngoài cluster. |
| **LoadBalancer** | Type Service xin cloud provider cấp 1 LB thật (ELB AWS, GLB GCP...). |
| **ExternalName** | Type Service làm DNS CNAME tới host ngoài — không route traffic. |
| **Headless** (`clusterIP: None`) | Service không có IP ảo. DNS trả về IP các Pod luôn. Dùng cho StatefulSet. |
| **Selector** | Phần Service chỉ ra "Pod nào thuộc tôi", dựa trên label. |
| **Endpoint / EndpointSlice** | Object K8s tự tạo chứa IP các Pod match selector. Là "danh sách shipper" của Service. |
| **port** (Service) | Port **Service** expose (client gọi). |
| **targetPort** (Service) | Port **container** thực sự listen. Service forward từ `port` → `targetPort`. |
| **nodePort** | Port mở trên node (chỉ áp dụng type NodePort/LoadBalancer). Range 30000-32767. |
| **kube-proxy** | Component chạy trên mỗi node, viết rule iptables/IPVS để forward traffic Service → Pod. |
| **CoreDNS** | DNS server trong cluster. Resolve `<service>.<namespace>.svc.cluster.local` → ClusterIP. |
| **FQDN** | Fully Qualified Domain Name — tên đầy đủ (`web.default.svc.cluster.local`). |
| **Session affinity** | Client A luôn được route tới cùng Pod (sticky). Mặc định `None` = round-robin. |
| **Ingress** | Lớp cao hơn Service, route HTTP theo host/path, SSL termination. (Module sau.) |

## ⚡ Vấn đề: Pod IP thay đổi, ai biết tìm?

Nhớ Module 03: Deployment self-heal. Pod chết, Pod mới tạo lại. Nhưng **Pod mới có IP khác**.

```bash
kubectl get pods -l app=web -o wide
# NAME                 IP           NODE
# web-abc12            10.42.0.15   orbstack
# web-def34            10.42.0.16   orbstack
# web-ghi56            10.42.0.17   orbstack

kubectl delete pod web-abc12
# Deployment tạo lại:
kubectl get pods -l app=web -o wide
# NAME                 IP           NODE
# web-def34            10.42.0.16   orbstack
# web-ghi56            10.42.0.17   orbstack
# web-xyz99            10.42.0.18   orbstack     ← IP mới, khác 10.42.0.15
```

Bây giờ nếu `backend` Pod cứng viết `connect 10.42.0.15` (IP cũ của `web`) → **fail**, vì IP đó không còn Pod nào.

Vấn đề này y hệt vấn đề **DNS trên Internet**: website host IP đổi liên tục, bạn không type IP vào trình duyệt — bạn type `google.com`, DNS giải quyết tên → IP hiện tại.

K8s giải bằng **Service**.

## 🏤 Analogy — Pod là nhà thuê, Service là địa chỉ bưu điện

> [!IMPORTANT]
> **Analogy — Thuê nhà vs địa chỉ bưu điện**
>
> **Pod** = bạn đang **thuê nhà**. IP Pod = địa chỉ căn nhà hiện tại. Khi bạn chuyển chỗ (Pod crash, Deployment tạo Pod mới), địa chỉ nhà **đổi**.
>
> **Vấn đề**: bạn bè, gia đình gửi thư cho bạn theo địa chỉ cũ → thư về sai nhà.
>
> **Service** = **địa chỉ bưu điện** đăng ký tên bạn. Người gửi thư chỉ cần nhớ "gửi cho Linh @Bưu điện số 5". Bạn update địa chỉ mới với bưu điện. Bưu điện tự chuyển thư tới nhà hiện tại.
>
> Nếu có **3 người cùng tên Linh** (3 replica Pod) ở 3 nhà khác nhau, bưu điện **chia thư luân phiên** (load balance round-robin): thư #1 tới nhà A, thư #2 tới nhà B, thư #3 tới nhà C, thư #4 lại tới A...
>
> Người gửi **không biết** có 3 Linh. Họ chỉ biết "Linh @Bưu điện số 5".

Service = **địa chỉ ổn định + load balancer** cho nhóm Pod có cùng label.

## 🗺 Service routing — sơ đồ end-to-end

```mermaid
flowchart LR
    Client[Pod backend<br/>'tôi muốn gọi web'] -->|curl http://web| DNS[CoreDNS<br/>web.default.svc.cluster.local<br/>→ 10.96.0.42]
    DNS --> SVC[Service 'web'<br/>ClusterIP: 10.96.0.42<br/>port: 80]
    SVC -->|kube-proxy iptables<br/>round-robin| P1[Pod web-abc12<br/>10.42.0.15:80]
    SVC --> P2[Pod web-def34<br/>10.42.0.16:80]
    SVC --> P3[Pod web-xyz99<br/>10.42.0.18:80]

    EP[Endpoints 'web':<br/>10.42.0.15:80<br/>10.42.0.16:80<br/>10.42.0.18:80] -.selector match.-> SVC

    style Client fill:#d4edda,stroke:#155724,color:#000
    style DNS fill:#fff3cd,stroke:#856404,color:#000
    style SVC fill:#d1ecf1,stroke:#0c5460,color:#000
    style EP fill:#fff3cd,stroke:#856404,color:#000
    style P1 fill:#d4edda,stroke:#155724,color:#000
    style P2 fill:#d4edda,stroke:#155724,color:#000
    style P3 fill:#d4edda,stroke:#155724,color:#000
```

4 thành phần:
1. **Client Pod** gọi tên `web` (ngắn) hoặc FQDN.
2. **CoreDNS** resolve tên → ClusterIP của Service.
3. **Service** có ClusterIP ổn định — không đổi suốt vòng đời Service.
4. **Endpoints** (K8s tự update) chứa IP:port của các Pod match selector.
5. **kube-proxy** viết iptables rule trên mỗi node: packet tới ClusterIP → DNAT tới 1 Pod IP ngẫu nhiên.

Mỗi khi Pod sinh/chết, K8s tự update Endpoints → kube-proxy tự re-sync iptables → client không biết, không cần làm gì.

## 🎬 Scenario — "Backend hardcode IP Pod, mỗi lần self-heal là fail"

**WHO:** Khoa, backend dev. Service Python gọi Redis.
**WHAT:** Code viết `redis.Redis(host="10.42.0.17")` — IP Pod Redis hiện tại. Chạy ngon.
**WHEN:** Vài giờ sau, Redis Pod OOM → Deployment tạo Pod mới IP `10.42.0.19` → backend fail hàng loạt `ConnectionError`.

**Giải**: xoá IP khỏi code, dùng **Service DNS**:

```python
redis.Redis(host="redis")           # hoặc "redis.default.svc.cluster.local"
```

Tạo Service `redis` với selector match Pod Redis. Giờ:
- Pod Redis chết + tái tạo → IP đổi → **Service endpoints tự update** → DNS trỏ đúng Pod mới.
- Backend không đổi gì cả.

Đây là pattern căn bản mọi microservice K8s dùng. Sau module này, bạn sẽ không bao giờ hardcode IP Pod nữa.

## 📝 Service YAML đầu tiên

Trước tiên tạo lại Deployment từ Module 03:

```bash
mkdir -p ~/k8s-lab-04 && cd ~/k8s-lab-04
```

File `web-deploy.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web                         # label này sẽ bị Service select
    spec:
      containers:
        - name: nginx
          image: nginx:1.27-alpine
          ports:
            - containerPort: 80
              name: http
          resources:
            requests: {cpu: "50m", memory: "64Mi"}
            limits:   {cpu: "200m", memory: "128Mi"}
```

File `web-svc.yaml`:

```yaml
apiVersion: v1                    # Service thuộc core API group — như Pod
kind: Service
metadata:
  name: web                       # tên Service — sẽ là tên DNS trong cluster
  labels:
    app: web
spec:
  type: ClusterIP                 # (mặc định) chỉ reach được trong cluster
  selector:                       # Pod nào có label này thuộc Service
    app: web                      # PHẢI match label của Pod (không phải Deployment)
  ports:
    - name: http                  # tên port — hữu ích khi có nhiều port
      protocol: TCP               # TCP (default), UDP, hoặc SCTP
      port: 80                    # port Service expose (client gọi)
      targetPort: 80              # port container listen (có thể là số HOẶC tên port trong Pod)
```

### `port` vs `targetPort` — chỗ beginner hay rối

- **`port`** = port **Service** expose cho client. Client gọi `web:80`.
- **`targetPort`** = port **container** thực sự listen. nginx container listen `80`, nên `targetPort: 80`.

2 port có thể khác nhau:

```yaml
spec:
  ports:
    - port: 80                    # client gọi web:80
      targetPort: 8080            # Service forward tới container:8080
```

Dùng khi container listen port khác với port muốn expose. Ví dụ Django app chạy :8000, bạn muốn client thấy :80 → `port: 80, targetPort: 8000`.

Dùng **tên port** thay vì số (an toàn hơn — đổi `containerPort` không phải sửa Service):

```yaml
# Pod template
          ports:
            - containerPort: 80
              name: http              ← đặt tên
# Service
    - port: 80
      targetPort: http                ← reference bằng tên
```

> [!TIP]
> **Rule nhớ**: `port` = "**port** Service" (ngoài vào), `targetPort` = "**target** container" (đích đến). Đọc từ client ra app: `port → targetPort`.

### Apply + verify

```bash
kubectl apply -f web-deploy.yaml -f web-svc.yaml
# deployment.apps/web created
# service/web created

kubectl get svc web
# NAME   TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)   AGE
# web    ClusterIP   10.96.0.42     <none>        80/TCP    10s

kubectl get endpoints web
# NAME   ENDPOINTS                                      AGE
# web    10.42.0.15:80,10.42.0.16:80,10.42.0.17:80      10s
```

- `CLUSTER-IP` = IP ảo (ổn định) của Service. Khác với Pod IP.
- `EXTERNAL-IP` = `<none>` vì type ClusterIP.
- `ENDPOINTS` = 3 Pod IP:targetPort — K8s tự điền dựa trên selector.

> [!IMPORTANT]
> **Endpoints không phải Service**. Service là "địa chỉ ổn định". Endpoints là "danh sách địa chỉ Pod hiện tại". Khi debug "Service không hoạt động", **kiểm tra Endpoints ngay** — nếu trống → selector sai.

Phiên bản newer của K8s có **EndpointSlice** (chia nhỏ hơn, scale tốt hơn):

```bash
kubectl get endpointslices -l kubernetes.io/service-name=web
```

Dùng tương đương Endpoints, nhưng efficient hơn cho Service có >100 Pod.

## 🧪 Test Service từ Pod khác

Tạo Pod debug tạm:

```bash
kubectl run -it --rm debug --image=nicolaka/netshoot --restart=Never -- sh
```

- `nicolaka/netshoot` = image chứa đủ tool network (`curl`, `dig`, `nslookup`, `tcpdump`...).
- `--rm` = xoá Pod sau khi exit.
- `--restart=Never` = không tạo Deployment, chỉ 1 Pod một lần.

Trong Pod debug:

```sh
# Test theo tên ngắn (cùng namespace default)
~ # curl -s http://web | head -1
<!DOCTYPE html>

# Test theo FQDN
~ # curl -s http://web.default.svc.cluster.local | head -1
<!DOCTYPE html>

# DNS lookup
~ # dig +short web.default.svc.cluster.local
10.96.0.42

# Nhiều request liên tiếp — xem có round-robin không
~ # for i in 1 2 3 4 5 6; do curl -s http://web -o /dev/null -w "%{remote_ip}\n"; done
# (Lưu ý: curl kết nối qua Service IP, không thấy Pod IP. Cách test round-robin ở Act dưới.)

~ # exit
```

Pod `debug` tự xoá sau exit.

## 🌐 DNS trong cluster — tên đầy đủ

Mọi Service có tên DNS theo format:

```
<service-name>.<namespace>.svc.cluster.local
```

Ví dụ:
- Service `web` trong namespace `default`: `web.default.svc.cluster.local`
- Service `db` trong namespace `prod`: `db.prod.svc.cluster.local`

### Short names

Tuỳ vị trí client, bạn có thể dùng tên ngắn hơn:

| Vị trí client | Tên ngắn nhất gọi được |
|---|---|
| Cùng namespace với Service | `web` |
| Khác namespace | `web.prod` (ngắn) hoặc FQDN |
| Mọi nơi | FQDN `web.prod.svc.cluster.local` |

Lý do: `/etc/resolv.conf` trong Pod có `search default.svc.cluster.local svc.cluster.local cluster.local`:

```sh
~ # cat /etc/resolv.conf
search default.svc.cluster.local svc.cluster.local cluster.local
nameserver 10.96.0.10            # ClusterIP của CoreDNS
options ndots:5
```

Khi gọi `web`, resolver thử `web.default.svc.cluster.local` trước (do search list).

> [!TIP]
> **Rule production**: luôn dùng **FQDN** cho cross-namespace call, hoặc `<service>.<namespace>` tối thiểu. Tên ngắn `web` chỉ nên dùng trong cùng namespace — tránh nhầm lẫn khi app chuyển namespace.

### CoreDNS — DNS server trong cluster

CoreDNS là Pod chạy trong namespace `kube-system`:

```bash
kubectl get pods -n kube-system -l k8s-app=kube-dns
# NAME                       READY   STATUS
# coredns-xxx                1/1     Running
# coredns-yyy                1/1     Running (nếu HA)
```

Mỗi Pod bạn tạo tự có `/etc/resolv.conf` trỏ tới ClusterIP của Service `kube-dns` → CoreDNS. Bạn không cấu hình gì, tất cả tự động.

## 🎬 Scenario — "Service của tao chạy, Endpoints trống, vì sao?"

**WHO:** Mai, QA, deploy Deployment `app` + Service `app`.
**WHAT:** `kubectl get svc app` thấy có ClusterIP. `curl http://app` từ Pod test **timeout**. `kubectl get endpoints app` → **trống**.
**WHEN:** Debug 30 phút chưa tìm được.

**Chẩn đoán 3 bước**:

```bash
# 1. Selector của Service là gì?
kubectl describe svc app | grep Selector
# Selector:  app=App              ← viết hoa chữ A

# 2. Labels của Pod là gì?
kubectl get pods --show-labels
# app-xxx   app=app,pod-template-hash=...   ← viết thường
```

**Sai ở casing**. `app=App` ≠ `app=app`. Mai copy-paste Service YAML từ repo cũ, selector có uppercase "App".

```yaml
# Fix:
spec:
  selector:
    app: app          # match đúng label Pod
```

```bash
kubectl apply -f svc.yaml
kubectl get endpoints app
# ENDPOINTS: 10.42.0.15:80,10.42.0.16:80,10.42.0.17:80    ✅
```

> [!TIP]
> **90% case Endpoints trống** = selector-label mismatch. Label trong K8s **case-sensitive, exact match**. `app: Web` khác `app: web`.

## 🎛 Service types — khi nào dùng cái gì

### ClusterIP (default)

- IP ảo, chỉ reach **trong cluster**.
- Dùng cho **mọi internal service** (backend, DB, cache).
- 95% Service bạn tạo sẽ là type này.

### NodePort

- Mở 1 port trên **mọi node** (range 30000-32767), forward tới Service.
- Reach từ ngoài cluster: `http://<any-node-IP>:<nodePort>`.
- Dùng cho: dev/demo nhanh, legacy. Production dùng Ingress tốt hơn.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-np
spec:
  type: NodePort
  selector:
    app: web
  ports:
    - port: 80
      targetPort: 80
      nodePort: 30080           # (tuỳ chọn) cố định port, bỏ qua thì random trong range
```

```bash
kubectl apply -f web-np.yaml
kubectl get svc web-np
# TYPE       CLUSTER-IP     EXTERNAL-IP   PORT(S)        AGE
# NodePort   10.96.0.55     <none>        80:30080/TCP   5s

# Trên Mac (OrbStack expose node port):
curl http://localhost:30080
```

> [!NOTE]
> OrbStack forward NodePort ra `localhost` tự động. Trên cluster thật (EKS, GKE), bạn phải truy cập node IP thực — `kubectl get nodes -o wide` lấy EXTERNAL-IP.

### LoadBalancer

- K8s yêu cầu **cloud provider** cấp 1 LB thật (ELB AWS, GLB GCP, Azure LB).
- `EXTERNAL-IP` sẽ nhận IP public sau 30-60s.
- Chi phí: 1 LB cloud = $15-25/tháng.
- **OrbStack**: emulate bằng cách expose qua host.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-lb
spec:
  type: LoadBalancer
  selector:
    app: web
  ports:
    - port: 80
      targetPort: 80
```

Dùng cho: expose service ra public internet. Trong production thường **không dùng trực tiếp** — mọi thứ đi qua 1 Ingress chung (1 LB cho toàn cluster) để tiết kiệm.

### Headless (`clusterIP: None`)

- **Không có ClusterIP**. DNS lookup trả về **list IP của tất cả Pod** match selector.
- Dùng cho StatefulSet (vd Redis cluster, Cassandra), khi client cần biết từng Pod riêng.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-headless
spec:
  clusterIP: None                 # đặc trưng headless
  selector:
    app: web
  ports:
    - port: 80
      targetPort: 80
```

```sh
~ # dig +short web-headless.default.svc.cluster.local
10.42.0.15
10.42.0.16
10.42.0.18
# Trả 3 IP luôn — client tự chọn
```

### ExternalName

- CNAME DNS tới host ngoài — không route traffic.
- Dùng khi: migration dần từ host cũ sang Service nội.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: legacy-db
spec:
  type: ExternalName
  externalName: db.old-datacenter.example.com
```

App gọi `legacy-db` → DNS trả CNAME → resolve host ngoài. Không có Pod, không có port forward.

### Sơ đồ phạm vi reach

```mermaid
flowchart TB
    Internet[Internet / Public user] -->|public IP:80| LB[LoadBalancer<br/>cloud LB thật]
    Internet -->|node-IP:30080| NP[NodePort<br/>mở port trên mỗi node]
    LAN[LAN / Office] -->|node-IP:30080| NP
    LB -.forward.-> SVC[Service ClusterIP<br/>10.96.x.x]
    NP -.forward.-> SVC
    InCluster[Pod khác trong cluster] -->|DNS: app:80| SVC
    SVC -->|kube-proxy| Pods[Pod 1, 2, 3<br/>10.42.x.x]

    style Internet fill:#f8d7da,stroke:#721c24,color:#000
    style LAN fill:#fff3cd,stroke:#856404,color:#000
    style InCluster fill:#d4edda,stroke:#155724,color:#000
    style LB fill:#d1ecf1,stroke:#0c5460,color:#000
    style NP fill:#d1ecf1,stroke:#0c5460,color:#000
    style SVC fill:#d1ecf1,stroke:#0c5460,color:#000
    style Pods fill:#d4edda,stroke:#155724,color:#000
```

### So sánh nhanh

| Type | Reach từ đâu | Có ClusterIP? | Khi dùng |
|---|---|---|---|
| **ClusterIP** | Trong cluster | Có | Internal service (95%) |
| **NodePort** | Ngoài cluster qua node IP | Có | Dev/demo, legacy |
| **LoadBalancer** | Public internet qua cloud LB | Có | Expose service riêng ra ngoài |
| **Headless** | Trong cluster, trực tiếp tới Pod | Không | StatefulSet, custom discovery |
| **ExternalName** | — (CNAME only) | Không | Migration, alias ngoài |

## 🧰 Cheat sheet lệnh module

| Việc | Lệnh |
|---|---|
| Apply Service | `kubectl apply -f web-svc.yaml` |
| List Service | `kubectl get svc` |
| Xem chi tiết | `kubectl describe svc web` |
| Xem Endpoints | `kubectl get endpoints web` |
| Xem EndpointSlice | `kubectl get endpointslices -l kubernetes.io/service-name=web` |
| DNS test từ Pod tạm | `kubectl run -it --rm debug --image=nicolaka/netshoot --restart=Never -- sh` |
| Trong debug Pod: DNS lookup | `dig +short web.default.svc.cluster.local` |
| Trong debug Pod: HTTP test | `curl -s http://web | head -3` |
| Port-forward từ Mac → Service | `kubectl port-forward svc/web 8080:80` |
| Xem labels Pod | `kubectl get pods --show-labels` |
| Xoá Service | `kubectl delete svc web` (Pod vẫn còn — Service chỉ là route layer) |

## 🧪 Lab chaos — "Service có nhưng request không vào, vì sao?"

Tình huống: bạn deploy Deployment + Service cho team backend. Gặp 5 kiểu lỗi phổ biến nhất. Qua 7 Act.

### Act 1 — Setup baseline

```bash
mkdir -p ~/k8s-lab-04 && cd ~/k8s-lab-04
```

Tạo `web-deploy.yaml` và `web-svc.yaml` (copy từ phần "Service YAML đầu tiên" ở trên).

```bash
kubectl apply -f web-deploy.yaml -f web-svc.yaml

kubectl get deploy,svc,endpoints -l app=web
# NAME                   READY   UP-TO-DATE   AVAILABLE   AGE
# deployment.apps/web    3/3     3            3           20s
#
# NAME          TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)   AGE
# service/web   ClusterIP   10.96.0.42     <none>        80/TCP    20s
#
# NAME            ENDPOINTS                                      AGE
# endpoints/web   10.42.0.15:80,10.42.0.16:80,10.42.0.17:80      20s
```

Endpoints có 3 IP → selector match đúng Pod.

### Act 2 — Test DNS từ Pod debug

```bash
kubectl run -it --rm debug --image=nicolaka/netshoot --restart=Never -- sh
```

Trong Pod:

```sh
~ # dig +short web
10.96.0.42
~ # dig +short web.default.svc.cluster.local
10.96.0.42
~ # curl -s http://web | grep -i welcome
<title>Welcome to nginx!</title>
~ # exit
```

🟢 Service hoạt động. Đóng Pod debug.

### Act 3 — Chaos 1: Selector sai → Endpoints trống

Edit `web-svc.yaml`:

```yaml
spec:
  selector:
    app: web-v2          # ❌ đổi từ app: web
```

```bash
kubectl apply -f web-svc.yaml
# service/web configured

kubectl get endpoints web
# NAME   ENDPOINTS   AGE
# web    <none>      5m         ← TRỐNG
```

Test từ Pod debug:
```sh
~ # curl http://web --max-time 3
curl: (28) Connection timed out after 3000 ms
```

**Triệu chứng kinh điển**: Service tồn tại, DNS resolve được ClusterIP, nhưng kết nối hang/refuse. Nguyên nhân: Endpoints trống → không có Pod đích để forward.

Debug reflex:

```bash
# 1. Check endpoints
kubectl get endpoints web
# TRỐNG — là đây

# 2. Check selector
kubectl describe svc web | grep -i selector
# Selector:  app=web-v2

# 3. Check Pod labels
kubectl get pods --show-labels
# web-abc12   1/1   Running   app=web,pod-template-hash=...
# → labels Pod là app=web, selector tìm app=web-v2 → không match
```

Fix: sửa selector về `app: web`:

```yaml
spec:
  selector:
    app: web
```

```bash
kubectl apply -f web-svc.yaml
kubectl get endpoints web
# web   10.42.0.15:80,10.42.0.16:80,10.42.0.17:80   7m   ← lại đầy
```

> [!IMPORTANT]
> **Lỗi #1 phổ biến khi học Service**: selector mismatch label Pod. Checklist debug: (1) `kubectl get endpoints` — trống là dấu hiệu chắc chắn. (2) `kubectl describe svc` — xem selector. (3) `kubectl get pods --show-labels` — xem labels. Match tay, tìm chỗ sai.

### Act 4 — Chaos 2: targetPort sai → connection refused

Edit `web-svc.yaml`:
```yaml
  ports:
    - port: 80
      targetPort: 8080        # ❌ nginx listen 80, không 8080
```

```bash
kubectl apply -f web-svc.yaml
kubectl get endpoints web
# web   10.42.0.15:8080,10.42.0.16:8080,10.42.0.17:8080   8m   ← Endpoints có, nhưng port sai
```

Test:
```sh
~ # curl http://web --max-time 3
curl: (7) Failed to connect to web port 80: Connection refused
```

**Khác với Act 3**: Endpoints không trống (vì selector đúng), nhưng Pod không listen port đó.

Debug:
```bash
kubectl exec web-abc12 -- ss -tlnp
# LISTEN  0  511  0.0.0.0:80  ...           ← listen 80, không 8080
```

Fix: sửa `targetPort: 80`.

> [!TIP]
> **Phân biệt 2 lỗi**: `Connection timeout` (hang) → Endpoints trống (selector sai). `Connection refused` (nhanh) → port không mở ở đích (targetPort sai). 2 loại lỗi, 2 nguyên nhân.

### Act 5 — Chaos 3: Load balance round-robin

Để xem Service có load balance không, cần cách identify "request đi vào Pod nào". Trick: sửa index.html của mỗi Pod khác nhau.

```bash
# Lấy 3 Pod name
PODS=$(kubectl get pods -l app=web -o name)
echo "$PODS"

# Sửa index.html mỗi Pod có nội dung riêng
for p in $PODS; do
  NAME=$(echo $p | cut -d/ -f2)
  kubectl exec $p -- sh -c "echo 'Pod: $NAME' > /usr/share/nginx/html/index.html"
done

# Verify
kubectl exec $(echo "$PODS" | head -1) -- cat /usr/share/nginx/html/index.html
# Pod: web-abc12
```

> [!NOTE]
> Trick này chỉ cho lab. Thực tế đừng sửa trực tiếp file trong Pod — thay đổi mất khi Pod restart. Dùng ConfigMap / build vào image.

Từ Pod debug test 10 request:
```sh
~ # for i in $(seq 1 10); do curl -s http://web; done
Pod: web-abc12
Pod: web-def34
Pod: web-xyz99
Pod: web-abc12
Pod: web-def34
...
```

Thấy 3 Pod name xoay vòng → **round-robin load balance** hoạt động (gần như — thực tế kube-proxy iptables random, không strict round-robin, nhưng phân phối đều).

### Act 6 — Chaos 4: Delete tất cả Pod cùng lúc

```bash
kubectl delete pods -l app=web
# pod "web-abc12" deleted
# pod "web-def34" deleted
# pod "web-xyz99" deleted
```

Terminal song song chạy watch:
```bash
kubectl get pods -l app=web -w
```

Theo dõi — trong 5-10 giây, Deployment tạo lại 3 Pod mới (self-heal, Module 03).

Trong lúc đó, Endpoints update **động**:
```bash
kubectl get endpoints web -w
# ENDPOINTS trống vài giây
# Rồi IP mới xuất hiện dần
```

Từ Pod debug, trong lúc đó test:
```sh
~ # while true; do curl -s http://web --max-time 2 -o /dev/null -w "%{http_code}\n"; sleep 0.5; done
# 200
# 000  (fail vì tất cả Pod đang ready)
# 000
# 200  (Pod mới ready)
# 200
```

> [!IMPORTANT]
> **Insight**: Service **tự động phản ứng** khi Pod sinh/chết. Bạn không cần update Service gì cả. Endpoints update theo real-time. Đây là lý do Pattern "Deployment + Service + DNS" là tiêu chuẩn của mọi microservice K8s.

### Act 7 — Chaos 5: NodePort cho demo bên ngoài

Tạo thêm 1 Service NodePort để expose ra Mac:

```yaml
# web-np.yaml
apiVersion: v1
kind: Service
metadata:
  name: web-np
spec:
  type: NodePort
  selector:
    app: web
  ports:
    - port: 80
      targetPort: 80
      nodePort: 30080
```

```bash
kubectl apply -f web-np.yaml
kubectl get svc web-np
# TYPE       CLUSTER-IP     EXTERNAL-IP   PORT(S)        AGE
# NodePort   10.96.0.78     <none>        80:30080/TCP   5s
```

Từ Mac (không trong cluster):
```bash
curl http://localhost:30080
# Pod: web-xxx    (một Pod bất kỳ)
```

OrbStack tự forward NodePort ra localhost. Mở `http://localhost:30080` trong trình duyệt — thấy "Pod: web-..." (refresh thấy đổi — round-robin).

> [!CAUTION]
> NodePort mặc định expose ra **mọi interface** của Node (0.0.0.0). Trên cluster production, firewall chặn range 30000-32767 ở border. OrbStack trên Mac — bạn nhớ: nếu ngồi cà phê, NodePort có thể mở cho mạng wifi. Chỉ dùng cho lab/dev.

### Dọn dẹp + Reflection

```bash
kubectl delete -f web-deploy.yaml -f web-svc.yaml -f web-np.yaml
# hoặc:
kubectl delete deploy,svc -l app=web
```

Reflection (Notes):

1. Service có `ClusterIP 10.96.0.42`. Bạn `kubectl delete svc web && kubectl apply -f web-svc.yaml` — ClusterIP mới có giữ nguyên không?
2. `curl http://web` từ Pod debug cùng namespace vs `curl http://web.default.svc.cluster.local` — khác nhau gì về DNS lookup?
3. Endpoints trống — bạn liệt kê 3 nguyên nhân có thể.
4. `port: 80, targetPort: 8080` nghĩa là gì? Client gọi port nào? Container listen port nào?
5. Tại sao production dùng **Ingress** thay vì nhiều NodePort / LoadBalancer?

Trả lời được = thấm Service.

## 🚫 Pitfalls thường gặp

### Pitfall 1 — Confuse Service labels vs selector

Service có 2 chỗ labels:

```yaml
metadata:
  labels:
    app: web           # label CỦA Service object — chỉ để search `kubectl get svc -l app=web`
spec:
  selector:
    app: web           # label Service DÙNG để tìm Pod — quan trọng cho routing
```

**Chỗ matter**: `spec.selector`. `metadata.labels` chỉ dán nhãn cho chính Service.

### Pitfall 2 — Expect service IP survive delete

`kubectl delete svc web && kubectl apply -f web-svc.yaml` → ClusterIP **mới toanh** (không giữ IP cũ). Nếu client cache IP cũ → fail. **Luôn dùng DNS name, không IP**.

### Pitfall 3 — Tên Service có dấu `_` (underscore)

DNS không cho `_` trong hostname. Service name phải là **lowercase alphanumeric + `-`** (RFC 1123 label). `my_service` → lỗi apply.

### Pitfall 4 — NodePort conflict

`nodePort: 30080` — nếu đã có Service khác giữ port này, apply fail. Bỏ qua `nodePort:` để K8s tự chọn random, hoặc chọn port khác.

### Pitfall 5 — Selector match Pod ngoài Deployment

Selector không giới hạn phạm vi — **mọi Pod** cùng namespace match label sẽ vào Service:

```yaml
# Pod lạ bạn tạo tay
metadata:
  name: rogue-pod
  labels:
    app: web           # match selector Service "web"!
```

→ `rogue-pod` tự động vào Endpoints của Service `web`. Service forward traffic tới cả nó. Rất khó debug nếu không để ý.

**Prevention**: dùng label chi tiết hơn, ví dụ `app: web, tier: frontend` thay vì chỉ `app: web`. Và chỉ tạo Pod qua Deployment.

## ✅ Check — bạn đã sẵn sàng cho Module 05?

- [ ] Bạn giải thích được "tại sao Service" bằng ngôn ngữ nhà cho thuê + bưu điện.
- [ ] Bạn viết được Service YAML cho type ClusterIP không copy-paste.
- [ ] Bạn phân biệt được `port` (Service expose) vs `targetPort` (container listen).
- [ ] Bạn biết tên DNS đầy đủ của Service: `<name>.<namespace>.svc.cluster.local`.
- [ ] Bạn biết **lỗi #1 Endpoints trống** → kiểm tra selector match Pod labels.
- [ ] Bạn phân biệt "Connection timeout" (Endpoints trống) vs "Connection refused" (targetPort sai).
- [ ] Bạn biết 4 Service types (ClusterIP, NodePort, LoadBalancer, Headless, ExternalName) và khi nào dùng.
- [ ] Bạn test được DNS bằng `kubectl run -it --rm debug --image=nicolaka/netshoot`.
- [ ] Bạn hiểu Endpoints update **tự động** khi Pod sinh/chết (dùng `-w` để xác nhận).

Pass hết → bạn hoàn thành **Phase 1 K8s** (Pod + Deployment + Service + DNS = 4 primitive cốt lõi). Giờ bạn deploy được 1 microservice từ 0.

Tiếp theo [Module 05 — ConfigMap & Secret](05-configmap-va-secret.vi.md) để xử lý config, secrets, env vars — những thứ **không** nên hardcode vào image.

## 📚 Đọc thêm

- [Kubernetes.io — Service](https://kubernetes.io/docs/concepts/services-networking/service/) — chính thức.
- [Kubernetes.io — DNS for Services and Pods](https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/) — mọi quy tắc DNS.
- [Kubernetes.io — EndpointSlices](https://kubernetes.io/docs/concepts/services-networking/endpoint-slices/) — thay thế Endpoints cho large scale.
- [Debug Services](https://kubernetes.io/docs/tasks/debug/debug-application/debug-service/) — official debug guide — rất đáng đọc.
- [CoreDNS docs](https://coredns.io/manual/toc/) — nếu muốn hiểu sâu DNS trong cluster.

---

**Tiếp theo:** [Module 05 — ConfigMap & Secret](05-configmap-va-secret.vi.md)
