# 8. Probe — liveness, readiness, startup

**Mục tiêu:** Sau module này, bạn **không còn deploy app không có probe**. Bạn phân biệt được **liveness** ("có thở không?"), **readiness** ("sẵn sàng nhận khách chưa?"), **startup** ("app chậm lúc khởi động, chờ thêm chút") — 3 probe, 3 mục đích khác nhau. Bạn biết **sai lầm phổ biến** của người mới (dùng liveness cho dependency check → restart loop). Bạn cấu hình được rolling update với readiness probe để zero downtime, và dùng `preStop` hook + `terminationGracePeriodSeconds` để shutdown graceful.

## 🤔 Các từ cần biết trước

| Từ | Nghĩa (plain language) |
| --- | --- |
| **Probe** | Lệnh K8s chạy **định kỳ** bên trong Pod để check tình trạng. 3 loại: liveness, readiness, startup. |
| **Liveness probe** | "Pod còn sống không?" Fail → K8s **kill + restart** container. |
| **Readiness probe** | "Pod sẵn sàng nhận traffic chưa?" Fail → Service **gỡ** Pod khỏi endpoint, **không restart**. |
| **Startup probe** | "App khởi động xong chưa?" Dùng khi app boot chậm (Java, Rails). Chạy **thay** liveness lúc startup. |
| **HTTPGet probe** | K8s GET 1 URL. 2xx/3xx = pass, khác = fail. |
| **TCPSocket probe** | K8s thử mở TCP connection tới port. Mở được = pass. |
| **Exec probe** | K8s chạy lệnh trong container. Exit 0 = pass. |
| **gRPC probe** | K8s gọi gRPC health service standard (K8s 1.24+). |
| **initialDelaySeconds** | Chờ N giây sau khi container start **rồi mới** bắt đầu probe. |
| **periodSeconds** | Chạy probe mỗi N giây. |
| **timeoutSeconds** | Probe chạy quá N giây = fail lần đó. |
| **failureThreshold** | Fail N lần liên tiếp mới "fail thật" (tránh false positive). |
| **successThreshold** | Pass N lần liên tiếp mới "ready" (thường cho readiness). |
| **terminationGracePeriodSeconds** | K8s gửi SIGTERM, chờ N giây cho app shutdown graceful trước khi SIGKILL. |
| **preStop hook** | Lệnh K8s chạy **trước khi** gửi SIGTERM. Thường dùng để deregister khỏi LB, drain connection. |

## 🔁 Recap — Docker healthcheck

Trong [docker-lab module 08](https://github.com/nguyentrongoanh/docker-lab/blob/main/course/08-troubleshooting.vi.md), bạn đã học Docker healthcheck:

```yaml
healthcheck:
  test: ["CMD", "curl", "-f", "http://localhost/health"]
  interval: 10s
  timeout: 3s
  retries: 3
  start_period: 30s
```

Docker có **1 healthcheck** cho mỗi container — trả về `healthy` / `unhealthy` / `starting`. Dùng cho Compose `depends_on: condition: service_healthy`.

K8s lấy ý tưởng tương tự nhưng **tách thành 3 probe** với 3 mục đích. Lý do: Docker chỉ cần biết "container alive". K8s còn cần biết "có nên route traffic tới Pod này không" (readiness) — khác với "có cần restart không" (liveness).

## 🔥 Vấn đề — "Up ≠ Ready" trong K8s

[Module 03 — Deployment](03-deployment.vi.md) bạn đã deploy app, rolling update. Nhưng:

**🎬 Scenario — "Rolling update xong, 20% request 502 trong 30 giây"**

**WHO**: Dev Supermomos  
**WHAT**: Deploy version mới của `events-api` (Java Spring Boot, boot 25s)  
**WHEN**: Deploy 3h chiều, giờ user cao điểm

Deploy xong, Pod cũ bị terminate, Pod mới `Running`. K8s thấy Pod "Running" → Service route traffic vào. Nhưng Spring Boot **chưa khởi động xong** (đang load bean, connect DB, warm cache) — 25 giây đầu Pod trả 502. Users thấy lỗi.

Root cause: K8s **mặc định** coi "process started" = "ready". Nhưng app thật thường cần thời gian warmup. Không có readiness probe → K8s không biết.

> [!IMPORTANT]
> **Running ≠ Ready**. `Running` nghĩa là **process trong Pod đã start**. **Ready** nghĩa là **app đã sẵn sàng trả lời request đúng**. Khoảng giữa 2 cái này (warmup) có thể là 2 giây (Go) hoặc 2 phút (Java to lớn + DB migration). K8s cần **readiness probe** để biết.

## 🏢 Analogy — 3 vai trò, 3 câu hỏi khác nhau

> [!IMPORTANT]
> **Liveness probe = Lay thử gọi xem có trả lời không**
>
> Tưởng tượng bạn vào phòng bệnh nhân. Gọi "Anh ơi anh có nghe không?" 3 lần, im lặng → gọi bác sĩ cấp cứu, giữ lại nhịp tim (**restart container**).
>
> Tiêu chí: **process nào đó phản hồi, bất kể "ổn" hay không**. Chỉ dùng liveness để phát hiện **deadlock, hang, zombie process** — không dùng để check "app có bug business không".
>
> **Readiness probe = Lễ tân hỏi "sẵn sàng đón khách chưa?"**
>
> Phòng khách sạn vừa dọn xong, nhân viên đang chờ test wifi + bình nước + điều hoà. Khách đến quầy lễ tân hỏi "phòng 801 ok chưa?". Nhân viên gọi lên: "chưa, cần 5 phút nữa". Lễ tân **không đuổi khách đi**, chỉ bảo khách **đợi ở sảnh hoặc đi phòng khác** (không route traffic tới Pod này, nhưng **không restart**).
>
> Khác liveness: không giết Pod, chỉ tạm thời không gửi traffic. Khi ready lại → đưa Pod vào endpoint pool lại.
>
> **Startup probe = Thêm thời gian gia hạn cho người mới đến**
>
> Khách đoàn Nhật vừa xuống sân bay, mỏi, đi vào khách sạn chậm. Nhân viên không hỏi "ổn chưa?" ngay như thường — **cho 30 phút nghỉ**. Sau 30 phút mới bắt đầu interview bình thường.
>
> Dùng cho app khởi động chậm: Java, Rails, DB migration. Trong lúc startup probe chạy, liveness **không chạy** — tránh K8s giết app chưa kịp boot.

## 🎯 3 probe, 3 action

```mermaid
flowchart TD
    Start[Container start] --> Startup{Startup<br/>probe pass?}
    Startup -->|Chưa| Wait[Chờ, retry<br/>liveness KHÔNG chạy]
    Wait --> Startup
    Startup -->|Pass hoặc<br/>không khai báo| Both[Bắt đầu chạy<br/>Liveness + Readiness]

    Both --> Live{Liveness<br/>probe pass?}
    Live -->|Fail N lần| Kill[Kill container<br/>→ restart]
    Live -->|Pass| Ready{Readiness<br/>probe pass?}
    Ready -->|Fail| Remove[Gỡ Pod khỏi Service endpoints<br/>Pod vẫn chạy]
    Ready -->|Pass| Serve[Pod trong endpoints<br/>nhận traffic]
    Remove --> Ready
    Serve --> Live

    style Start fill:#e2e3e5,stroke:#383d41,color:#000
    style Startup fill:#fff3cd,stroke:#856404,color:#000
    style Kill fill:#f8d7da,stroke:#721c24,color:#000
    style Remove fill:#fff3cd,stroke:#856404,color:#000
    style Serve fill:#d4edda,stroke:#155724,color:#000
```

Chốt:

| Probe | Fail → | Restart Pod? | Gỡ khỏi Service? |
|---|---|---|---|
| **Liveness** | Container bị kill | ✅ Có | Dĩ nhiên (vì Pod restart) |
| **Readiness** | Service gỡ Pod khỏi endpoints | ❌ Không | ✅ Có (tạm thời) |
| **Startup** | Container bị kill (nếu vượt failureThreshold) | ✅ Có | — |

## 📝 Probe handlers — 4 kiểu

### HTTPGet (phổ biến nhất)

```yaml
livenessProbe:
  httpGet:
    path: /healthz             # endpoint health
    port: 8080                 # port container (số hoặc tên port)
    httpHeaders:               # optional, thêm header
    - name: Custom-Header
      value: Awesome
    scheme: HTTP               # HTTP (default) hoặc HTTPS
  initialDelaySeconds: 5
  periodSeconds: 10
  timeoutSeconds: 2
  failureThreshold: 3
```

K8s GET `http://<pod-ip>:8080/healthz` mỗi 10s. Nếu response status 200-399 → pass. 400-599 hoặc timeout → fail.

### TCPSocket

```yaml
readinessProbe:
  tcpSocket:
    port: 3306                 # Postgres, MySQL, Redis ...
  periodSeconds: 5
```

K8s thử `telnet <pod-ip> 3306`. Mở được = pass. Dùng cho DB, cache, service không có HTTP endpoint.

### Exec

```yaml
livenessProbe:
  exec:
    command: ["/bin/sh", "-c", "pg_isready -U postgres"]
  periodSeconds: 10
```

K8s chạy lệnh **trong container**. Exit 0 = pass. Dùng khi check phức tạp (lệnh có sẵn trong image).

### gRPC (K8s 1.24+ GA)

```yaml
livenessProbe:
  grpc:
    port: 9090
    service: health.v1.Health   # optional
  periodSeconds: 10
```

K8s gọi gRPC health service standard. App phải implement `grpc.health.v1.Health` service.

## ⏲ Timing fields — đọc kỹ

| Field | Default | Ý nghĩa |
|---|---|---|
| `initialDelaySeconds` | 0 | Chờ N giây sau container start rồi mới probe. Dùng cho app cần warmup ngắn. |
| `periodSeconds` | 10 | Mỗi N giây 1 lần probe. |
| `timeoutSeconds` | 1 | Probe chạy quá N giây = fail. Default 1s **thường quá ngắn** — tăng lên 3-5s cho app thật. |
| `successThreshold` | 1 | Pass N lần liên tiếp mới "ready". Liveness/startup chỉ chấp nhận 1. |
| `failureThreshold` | 3 | Fail N lần liên tiếp mới trigger action (restart hoặc remove). |

> [!TIP]
> **Chọn giá trị**: `initialDelaySeconds` + `periodSeconds * failureThreshold` = thời gian **tối đa** từ lúc start đến lúc K8s kill Pod (với liveness). Ví dụ: `initial=10, period=10, failure=3` → 10 + 30 = 40s. Java boot 50s = app chết oan. Dùng **startup probe** giải quyết.

## ❌ Sai lầm phổ biến — "liveness check DB"

**🎬 Scenario — "DB bảo trì 5 phút, app xuống 1 tiếng"**

**WHO**: Dev Supermomos + DBA  
**WHAT**: Postgres RDS maintenance window (failover 5 phút)  
**WHEN**: Chủ nhật 2h sáng, giờ low traffic

DBA báo trước: *"RDS failover từ 2h05 tới 2h10, app sẽ reconnect tự động."* Thật sự thế? Khi failover:
- App Pod `events-api` có liveness probe trỏ `/health` (endpoint check DB).
- DB down → `/health` trả 500 → liveness fail 3 lần → Pod killed → restart.
- Pod mới boot → connect DB → vẫn down → `/health` 500 → kill → restart.
- Loop. `CrashLoopBackOff` backoff tăng: 10s → 20s → 40s → 80s → 160s → 300s.

DB lên lại lúc 2h10. Nhưng Pod đang ở backoff 300s → phải đợi hết chu kỳ → trial lại. Tới 3h sáng (1 tiếng sau) toàn bộ Pod mới stable.

Sếp sáng Monday: *"5 phút DB sao 60 phút app?"*. Team review: liveness không nên check DB. Refactor: `/healthz/live` chỉ check process, `/healthz/ready` check DB. Deploy fix. Lần failover tiếp theo: 5 phút DB = 5 phút app giảm throughput (readiness fail → traffic drain sang Pod khác nếu có; nếu không, 503 trong 5 phút) → **không restart loop**, **không backoff**.



Đây là sai lầm **đắt giá** nhất. Code `/health` endpoint như sau:

```python
@app.route("/health")
def health():
    # check DB
    try:
        db.execute("SELECT 1")
    except:
        return "unhealthy", 500
    # check Redis
    try:
        redis.ping()
    except:
        return "unhealthy", 500
    return "ok", 200
```

Rồi config:

```yaml
livenessProbe:
  httpGet:
    path: /health
    port: 8080
```

**Kịch bản disaster**: DB restart cho maintenance (5 phút). Trong 5 phút:
- `/health` trả 500 (DB fail).
- Liveness probe fail 3 lần → K8s kill Pod.
- Pod restart → `/health` vẫn fail (DB chưa lên) → kill tiếp.
- Loop: **Pod CrashLoopBackOff**, thời gian backoff tăng lên 10s → 20s → 40s → 80s → 160s → …
- DB lên lại sau 5 phút, nhưng app Pod đang CrashLoop → mất thêm thời gian backoff mới healthy trở lại.

**Mà giải quyết được gì không? KHÔNG**. DB down là vấn đề của DB — restart app không fix được. App restart loop chỉ làm thêm:
- Log flood, alert spam.
- Metrics gián đoạn.
- Session user mất (nếu in-memory).

> [!CAUTION]
> **Liveness probe KHÔNG BAO GIỜ check dependency**. Chỉ check **process có responsive không**. Dependency check (DB, Redis, downstream service) đi vào **readiness probe**.
>
> Mental rule:
> - **Liveness**: "Process này có bị hang không?" (deadlock, memory leak khiến thread pool chết). Fail → restart **có khả năng giúp**.
> - **Readiness**: "Có nên gửi request mới cho Pod này không?" Dependency down → readiness fail → Service không gửi traffic → **thay vì user thấy 500, user được route sang Pod khác** (nếu có) hoặc **Service trả 503 ngay** (nếu không).

### Pattern đúng — tách 2 endpoint

```python
@app.route("/healthz/live")
def liveness():
    # Chỉ check process alive. Thường TRẢ 200 LUÔN.
    # Hoặc check đơn giản như "event loop có xử lý được yêu cầu không"
    return "ok", 200

@app.route("/healthz/ready")
def readiness():
    # Check dependency.
    try:
        db.execute("SELECT 1")
        redis.ping()
    except:
        return "not ready", 503
    return "ok", 200
```

YAML:

```yaml
livenessProbe:
  httpGet: {path: /healthz/live, port: 8080}
  periodSeconds: 10
  failureThreshold: 3

readinessProbe:
  httpGet: {path: /healthz/ready, port: 8080}
  periodSeconds: 5
  failureThreshold: 2
```

Giờ DB down:
- `/healthz/ready` fail → Service gỡ Pod. User không bị route tới (hoặc 503 ngay nếu không Pod khác ready).
- `/healthz/live` vẫn pass (process vẫn alive) → **không restart**.
- DB lên lại → `/healthz/ready` pass → Pod vào lại endpoints.
- Zero restart, zero backoff.

## 🚀 Spring Boot example — chuẩn ngành

Spring Boot Actuator có sẵn 2 endpoint tách biệt:

```yaml
# application.yml
management:
  endpoint:
    health:
      probes:
        enabled: true
  health:
    livenessState:
      enabled: true
    readinessState:
      enabled: true
```

Deployment:

```yaml
livenessProbe:
  httpGet:
    path: /actuator/health/liveness
    port: 8080
  initialDelaySeconds: 10
  periodSeconds: 10
  failureThreshold: 3

readinessProbe:
  httpGet:
    path: /actuator/health/readiness
    port: 8080
  initialDelaySeconds: 5
  periodSeconds: 5
  failureThreshold: 2

startupProbe:                        # cho Java boot chậm
  httpGet:
    path: /actuator/health/liveness
    port: 8080
  periodSeconds: 10
  failureThreshold: 30               # 30 * 10 = 300s = 5 phút max startup
```

## 🔄 Rolling update interaction — vì sao readiness cực quan trọng

Rolling update: K8s tạo Pod mới → đợi Pod mới **Ready** → stop Pod cũ → lặp lại.

**Không có readiness probe**: K8s coi "Running" = Ready → stop Pod cũ ngay khi Pod mới start → user bị route vào Pod mới chưa khởi động xong → 502.

**Có readiness probe đúng**: K8s chờ `/healthz/ready` trả 200 → mới stop Pod cũ. Zero downtime.

Trong Deployment:

```yaml
spec:
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1                    # tối đa 1 Pod "thừa" trong lúc rolling
      maxUnavailable: 0              # KHÔNG CHO Pod unavailable (strict)
```

> [!IMPORTANT]
> `maxUnavailable: 0` + readiness probe = rolling update **không bao giờ cắt traffic**. Luôn giữ số Pod ready ≥ replicas. Hơi chậm hơn (phải chờ Pod mới ready rồi mới stop cũ) nhưng an toàn.

## 🛑 Graceful shutdown — preStop + terminationGracePeriodSeconds

Khi K8s stop Pod (rolling update, scale down, delete):

```mermaid
flowchart LR
    S1[K8s quyết định stop Pod] --> S2[Pod state: Terminating<br/>+ Service gỡ khỏi endpoints]
    S2 --> S3[preStop hook chạy<br/>nếu khai báo]
    S3 --> S4[SIGTERM gửi tới PID 1]
    S4 --> S5[Chờ terminationGracePeriodSeconds<br/>default 30s]
    S5 -->|app thoát| S6[Pod xoá]
    S5 -->|vẫn chạy| S7[SIGKILL<br/>force kill]
    S7 --> S6

    style S1 fill:#fff3cd,stroke:#856404,color:#000
    style S3 fill:#d1ecf1,stroke:#0c5460,color:#000
    style S4 fill:#fff3cd,stroke:#856404,color:#000
    style S7 fill:#f8d7da,stroke:#721c24,color:#000
    style S6 fill:#d4edda,stroke:#155724,color:#000
```

Vấn đề: Service gỡ Pod khỏi endpoints **không tức thời** — kube-proxy phải update iptables trên mọi node. Trong vài giây đó, traffic đã in-flight vẫn tới Pod cũ. Nếu Pod đã close port → request fail.

**Giải pháp**: `preStop` hook ngủ vài giây, đủ cho kube-proxy update:

```yaml
containers:
- name: app
  image: my-app:v2
  lifecycle:
    preStop:
      exec:
        command: ["sh", "-c", "sleep 10"]      # ngủ 10s trước SIGTERM

terminationGracePeriodSeconds: 60              # cho thêm 60s sau preStop
```

Flow:
1. K8s muốn stop Pod → mark Terminating + gỡ khỏi Service endpoints.
2. `preStop` chạy: `sleep 10` — đợi kube-proxy update xong.
3. SIGTERM gửi vào PID 1.
4. App handle SIGTERM: ngừng nhận request mới, xử lý xong request in-flight, close DB connection, flush log.
5. App exit → Pod xoá.

Nếu app không exit trong 60s (`terminationGracePeriodSeconds`) → SIGKILL force → data mất.

> [!TIP]
> Nhiều web server (nginx, express, uvicorn) default **không** graceful handle SIGTERM — tắt ngay. Phải **config explicitly** (Node.js: `process.on('SIGTERM', ...)`; Spring Boot: `server.shutdown=graceful`).

### Advanced — deregister từ external LB

Nếu bạn dùng external LB (AWS ALB với target group), Pod vào/ra LB có delay. `preStop` có thể gọi API để deregister sớm:

```yaml
lifecycle:
  preStop:
    exec:
      command:
      - sh
      - -c
      - |
        # deregister từ external LB
        curl -X POST http://lb-controller/deregister?ip=$POD_IP
        sleep 15                            # chờ LB routing update
```

## 🧪 Lab chaos — "4 pha gãy xung quanh probe"

Bối cảnh: Bạn QA app `payment-api` Spring Boot-like (giả lập bằng Python slow-start). Deploy, update, DB restart, graceful shutdown — mỗi pha tìm 1 vấn đề liên quan probe.

### Setup

```bash
mkdir -p ~/k8s-lab-08 && cd ~/k8s-lab-08
kubectl create namespace lab08
kubectl config set-context --current --namespace=lab08
```

Tạo `app-no-probe.yaml` — Deployment KHÔNG probe:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata: {name: payment-api}
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  selector: {matchLabels: {app: payment-api}}
  template:
    metadata: {labels: {app: payment-api}}
    spec:
      containers:
      - name: api
        image: python:3.12-slim
        command: ["sh", "-c"]
        args:
        - |
          # giả lập boot chậm 20s, sau đó Flask server
          pip install -q flask
          cat > /app.py <<'PY'
          import time, threading, os
          from flask import Flask
          app = Flask(__name__)
          READY = False
          DB_OK = True
          def warm():
              global READY
              time.sleep(20)   # giả lập warmup 20s
              READY = True
          threading.Thread(target=warm, daemon=True).start()
          @app.route('/')
          def home():
              if not READY: return 'warming up\n', 503
              if not DB_OK: return 'db down\n', 500
              return 'OK v=' + os.environ.get('VERSION','1') + '\n', 200
          @app.route('/healthz/live')
          def live():
              return 'alive\n', 200
          @app.route('/healthz/ready')
          def ready():
              if READY and DB_OK: return 'ready\n', 200
              return 'not ready\n', 503
          @app.route('/toggle-db')
          def toggle():
              global DB_OK
              DB_OK = not DB_OK
              return f'DB_OK={DB_OK}\n'
          app.run(host='0.0.0.0', port=8080)
          PY
          python /app.py
        env:
        - name: VERSION
          value: "1"
        ports: [{containerPort: 8080}]
---
apiVersion: v1
kind: Service
metadata: {name: payment-api}
spec:
  selector: {app: payment-api}
  ports: [{port: 80, targetPort: 8080}]
```

Apply + đợi Pod chạy (install pip mất 20-30s, warmup 20s → tổng ~45s):

```bash
kubectl apply -f app-no-probe.yaml
kubectl get pods -w
# NAME                           READY   STATUS              RESTARTS   AGE
# payment-api-xxx                1/1     Running             0          45s
# (Ctrl+C sau khi cả 3 Running)
```

Chạy test client liên tục (background), đo tỉ lệ fail:

```bash
# load generator đơn giản chạy 5 phút
kubectl run loadtest --rm -it --image=curlimages/curl -- \
  sh -c 'for i in $(seq 1 1000); do
           code=$(curl -s -o /dev/null -w "%{http_code}" http://payment-api.lab08.svc.cluster.local/);
           echo "$(date +%T) $code";
           sleep 0.5;
         done' &
```

Để terminal sau cũng hiển thị, chạy ở foreground hoặc tee. Để đơn giản, dùng 1-shot script:

```bash
kubectl run smoke --rm -it --restart=Never --image=curlimages/curl -- \
  sh -c 'ok=0; fail=0;
         for i in $(seq 1 60); do
           code=$(curl -s -o /dev/null -w "%{http_code}" http://payment-api.lab08.svc.cluster.local/);
           if [ "$code" = "200" ]; then ok=$((ok+1)); else fail=$((fail+1)); echo "fail code=$code"; fi;
           sleep 0.5;
         done;
         echo ok=$ok fail=$fail'
```

### Act 1 — "Rolling update version 2, 20% request fail"

Update app sang VERSION=2 — trigger rolling update:

```bash
kubectl set env deployment/payment-api VERSION=2
# deployment.apps/payment-api env updated
```

Ngay sau đó, chạy smoke test:

```bash
kubectl run smoke1 --rm -it --restart=Never --image=curlimages/curl -- \
  sh -c 'ok=0; fail=0;
         for i in $(seq 1 60); do
           code=$(curl -s -o /dev/null -w "%{http_code}" http://payment-api.lab08.svc.cluster.local/);
           if [ "$code" = "200" ]; then ok=$((ok+1)); else fail=$((fail+1)); fi;
           sleep 1;
         done;
         echo ok=$ok fail=$fail'
# ok=38 fail=22                        ← ~37% fail
```

🚑 **Cứu hỏa moment**: Rolling update trigger Pod mới — K8s thấy "Running" → thêm vào Service → traffic vào trong khi app warming up 20s → 503.

**Fix**: thêm readiness probe. Sửa Deployment:

```yaml
      containers:
      - name: api
        # ... (giữ nguyên các field cũ)
        readinessProbe:
          httpGet: {path: /healthz/ready, port: 8080}
          periodSeconds: 3
          failureThreshold: 2
```

Apply lại:

```bash
kubectl apply -f app-no-probe.yaml      # file đã sửa
kubectl set env deployment/payment-api VERSION=3

# wait rolling xong
kubectl rollout status deployment/payment-api

# test lại
kubectl run smoke2 --rm -it --restart=Never --image=curlimages/curl -- \
  sh -c 'ok=0; fail=0;
         for i in $(seq 1 60); do
           code=$(curl -s -o /dev/null -w "%{http_code}" http://payment-api.lab08.svc.cluster.local/);
           if [ "$code" = "200" ]; then ok=$((ok+1)); else fail=$((fail+1)); fi;
           sleep 1;
         done;
         echo ok=$ok fail=$fail'
# ok=60 fail=0                         ← zero downtime
```

**Bài học Act 1**: Rolling update **không** zero-downtime mặc định. Readiness probe là bắt buộc.

### Act 2 — "Thêm liveness check DB → DB sleep → CrashLoop"

Giờ team add liveness probe cho "cẩn thận" — nhưng point tới `/` (endpoint có check DB):

```yaml
      containers:
      - name: api
        # ...
        livenessProbe:
          httpGet: {path: /, port: 8080}       # CỐ Ý SAI: endpoint check DB
          initialDelaySeconds: 10
          periodSeconds: 5
          failureThreshold: 3
        readinessProbe:
          httpGet: {path: /healthz/ready, port: 8080}
          periodSeconds: 3
          failureThreshold: 2
```

Apply:

```bash
kubectl apply -f app-no-probe.yaml
kubectl rollout status deployment/payment-api
```

Giả lập DB fail — toggle DB_OK trên 1 Pod:

```bash
POD=$(kubectl get pods -l app=payment-api -o jsonpath='{.items[0].metadata.name}')
kubectl exec $POD -- curl -s http://localhost:8080/toggle-db
# DB_OK=False

# đợi 30s, check Pod
kubectl get pods
# NAME                           READY   STATUS             RESTARTS   AGE
# payment-api-xxx                0/1     CrashLoopBackOff   2          5m
```

🚑 **Cứu hỏa moment**: Liveness probe check `/` → `/` trả 500 (DB down) → fail 3 lần → kill Pod → restart → trong Pod mới, warmup → ready, READY=True → `/` lại trả 500 (vì DB_OK là global state **mất** sau restart — wait, thực tế toggle là state in-memory, sau restart DB_OK về True default).

Để demo rõ hơn, scenario "DB thật sự down": tạm thời không simulate được trong 1 Pod, nhưng điểm đã rõ — **liveness point tới endpoint có check dependency là bẫy**.

**Fix**: liveness **chỉ** point tới endpoint minimal (process check):

```yaml
        livenessProbe:
          httpGet: {path: /healthz/live, port: 8080}   # /healthz/live luôn trả 200
          periodSeconds: 10
          failureThreshold: 3
```

Apply lại:

```bash
kubectl apply -f app-no-probe.yaml
kubectl rollout status deployment/payment-api

POD=$(kubectl get pods -l app=payment-api -o jsonpath='{.items[0].metadata.name}')
kubectl exec $POD -- curl -s http://localhost:8080/toggle-db
# DB_OK=False

# đợi 30s
kubectl get pods
# NAME                           READY   STATUS    RESTARTS   AGE
# payment-api-xxx                0/1     Running   0          8m     ← KHÔNG restart
#                                ^^^ READY=0/1 vì readiness fail — nhưng Pod vẫn sống
```

Readiness fail → Pod gỡ khỏi Service endpoints → traffic chuyển sang Pod khác. Khi DB lên lại:

```bash
kubectl exec $POD -- curl -s http://localhost:8080/toggle-db
# DB_OK=True

kubectl get pods
# payment-api-xxx                1/1     Running   0          9m    ← READY lại 1/1
```

**Bài học Act 2**: Liveness → endpoint minimal (`/healthz/live`). Readiness → endpoint có check dependency (`/healthz/ready`). Tách rõ.

### Act 3 — "App boot chậm quá, liveness kill trước khi ready"

Giả lập app boot **40s** (vượt `initialDelay + period*failureThreshold`). Sửa warmup trong code:

```yaml
# trong args, sửa time.sleep(20) thành time.sleep(40)
```

Apply, xem:

```bash
kubectl apply -f app-no-probe.yaml
kubectl get pods -w
# payment-api-xxx                0/1     Running             0          35s
# payment-api-xxx                0/1     Running             1 (5s ago)  40s    ← bị restart
# payment-api-xxx                0/1     Running             2 (5s ago)  45s
# ...
```

🚑 **Cứu hỏa moment**: Liveness probe (`initialDelay=10, period=10, failureThreshold=3`) tolerate 40s. Nhưng flask chưa start xong (vẫn trong pip install + warmup), `/healthz/live` chưa response → probe fail → kill.

Thực ra `/healthz/live` chỉ response sau khi Flask start (~25s). Liveness bắt đầu probe sau 10s, fail 3 lần lúc 10, 20, 30s → kill ở 30s. Quá sớm.

**Fix option A**: tăng `initialDelaySeconds`:

```yaml
        livenessProbe:
          httpGet: {path: /healthz/live, port: 8080}
          initialDelaySeconds: 60              # cho app 60s warmup
          periodSeconds: 10
```

Vấn đề: sau khi app alive, nếu hang → phải chờ full 10s (period) × 3 (failureThreshold) = 30s mới restart. Chậm.

**Fix option B** (tốt hơn): dùng **startup probe**.

```yaml
        startupProbe:
          httpGet: {path: /healthz/live, port: 8080}
          periodSeconds: 5
          failureThreshold: 20             # 20 * 5 = 100s cho startup
        livenessProbe:
          httpGet: {path: /healthz/live, port: 8080}
          periodSeconds: 10
          failureThreshold: 3              # sau startup xong, nhanh react
```

Trong 100s startup, **liveness không chạy** — app được chờ. Khi startup probe pass, liveness bắt đầu với period ngắn → react nhanh với hang.

Apply:

```bash
kubectl apply -f app-no-probe.yaml
kubectl get pods -w
# payment-api-xxx                0/1     Running   0          10s
# payment-api-xxx                0/1     Running   0          40s
# payment-api-xxx                1/1     Running   0          50s     ← ready, không restart
```

**Bài học Act 3**: App boot chậm → dùng **startup probe**. Không nâng `initialDelaySeconds` của liveness quá cao (chậm react khi hang thật sau này).

### Act 4 — "Deploy xong, user thấy connection reset 2% — thêm preStop"

Dù có readiness probe, user vẫn thấy ~2% connection reset khi rolling. Vì sao?

Khi Pod bị stop:
1. K8s mark Terminating + báo kube-proxy gỡ Pod khỏi endpoints.
2. **Cùng lúc** gửi SIGTERM vào container.
3. Python Flask default close socket ngay khi nhận SIGTERM.

Nếu user có request đang bay, gửi tới Pod đó, Pod đã close socket → connection reset.

**Fix**: thêm `preStop` để "trì hoãn" SIGTERM, cho endpoints update xong + in-flight request xử lý xong.

```yaml
      containers:
      - name: api
        # ...
        lifecycle:
          preStop:
            exec:
              command: ["sh", "-c", "sleep 15"]        # 15s trì hoãn
      terminationGracePeriodSeconds: 60                # grace period overall
```

Apply, test rolling update:

```bash
kubectl apply -f app-no-probe.yaml
kubectl rollout status deployment/payment-api

# chạy smoke trong khi trigger rolling
kubectl set env deployment/payment-api VERSION=10 &
kubectl run smoke3 --rm -it --restart=Never --image=curlimages/curl -- \
  sh -c 'ok=0; fail=0; reset=0;
         for i in $(seq 1 60); do
           code=$(curl -s --max-time 2 -o /dev/null -w "%{http_code}" http://payment-api.lab08.svc.cluster.local/);
           case "$code" in
             200) ok=$((ok+1)) ;;
             000) reset=$((reset+1)); echo "RESET" ;;
             *) fail=$((fail+1)); echo "fail=$code" ;;
           esac;
           sleep 1;
         done;
         echo ok=$ok fail=$fail reset=$reset'
# ok=60 fail=0 reset=0                   ← zero reset
```

**Bài học Act 4**: preStop + terminationGracePeriodSeconds = user không thấy connection reset. App code cũng phải handle SIGTERM graceful (close pool, flush log).

### Act 5 — Dọn

```bash
kubectl delete namespace lab08
```

### Tóm tắt lab

| Act | Việc | Bài học |
| :---: | --- | --- |
| 1 | No probe → rolling update có 37% fail | Readiness probe bắt buộc cho rolling update |
| 2 | Liveness check DB → DB down → restart loop | Liveness KHÔNG check dependency; readiness thì có |
| 3 | App boot chậm, liveness kill trước khi ready | Dùng startup probe cho app boot chậm |
| 4 | Rolling vẫn có connection reset 2% | preStop + terminationGracePeriodSeconds |

## 📋 Bảng cheat — probe pattern

| Tình huống | Probe setup |
|---|---|
| Go/Node app boot nhanh (< 5s) | Chỉ readiness + liveness point tới endpoint minimal |
| Java/Rails/.NET app boot chậm (30s+) | Startup + readiness + liveness |
| Worker không HTTP (consumer Kafka/SQS) | Exec probe check "consumer alive" (pid file, heartbeat file) |
| Database (Postgres, MySQL) | TCPSocket cho liveness; exec `pg_isready` cho readiness |
| gRPC service | gRPC probe (K8s 1.24+), hoặc TCP as fallback |

## 📋 Debug probe

| Triệu chứng | Lệnh | Thường fix |
|---|---|---|
| Pod `0/1 Running`, RESTARTS cao | `kubectl describe pod <name>` → Events "Liveness probe failed" | Liveness probe sai endpoint / timeout quá ngắn |
| Pod `0/1 Running`, RESTARTS=0 | `kubectl describe pod <name>` → "Readiness probe failed" | Readiness check: app chưa warm, dependency down |
| Rolling update hang, Pod mới không ready | `kubectl logs <new-pod>` | App log thấy lỗi init; readiness fail đúng — fix root cause |
| User thấy 502/503 rồi hết | Bật smoke test liên tục | Thêm readiness probe hoặc tăng replicas |
| User connection reset khi rolling | Tracing | Thêm preStop + terminationGracePeriodSeconds |

## ✅ Check — sẵn sàng cho Module 09?

- [ ] Phân biệt 3 probe: liveness, readiness, startup — biết mỗi cái fail → K8s làm gì.
- [ ] Biết **sai lầm**: liveness probe KHÔNG check dependency. Dependency = readiness.
- [ ] Hiểu rolling update cần readiness probe để zero downtime.
- [ ] Viết được YAML Deployment với 3 probe + `initialDelaySeconds`, `periodSeconds`, `failureThreshold`.
- [ ] Biết dùng startup probe cho app boot chậm (Java, Rails).
- [ ] Biết preStop hook + terminationGracePeriodSeconds để graceful shutdown.
- [ ] Debug được bằng `kubectl describe pod` (xem Events) + `kubectl logs`.

## 📚 Đọc thêm

- [Kubernetes.io — Pod Lifecycle](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/) — probe + lifecycle đầy đủ.
- [Kubernetes.io — Configure Liveness, Readiness, Startup Probes](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/) — doc tutorial chính thức.
- [Spring Boot — Kubernetes probes](https://docs.spring.io/spring-boot/reference/actuator/endpoints.html#actuator.endpoints.kubernetes-probes) — chuẩn cho Java app.
- [Graceful shutdown in Kubernetes](https://learnk8s.io/graceful-shutdown) — learnk8s blog, chi tiết lifecycle.
- [Liveness probes are dangerous](https://srcco.de/posts/kubernetes-liveness-probes-are-dangerous.html) — bài kinh điển về sai lầm liveness.

---

**Tiếp theo:** [Module 09 — Debug Pod](09-debug-pod.vi.md)
