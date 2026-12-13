# 1. Kubernetes là gì và vì sao cần nó

**Mục tiêu:** Sau module này, bạn **giải thích được bằng lời thường** vì sao team dev chuyển từ Docker Compose sang Kubernetes, 3 vấn đề cốt lõi K8s giải quyết, và **khi nào KHÔNG cần K8s**. Bạn hiểu mental model "declarative state" — nền tảng của mọi thứ sau này. Chưa gõ lệnh nhiều; mục tiêu xây mental model vững.

## 🤔 Các từ cần biết trước

| Từ | Nghĩa (plain language) |
| --- | --- |
| **Orchestration** | Phối hợp, điều khiển nhiều thứ cùng chạy. Giống "nhạc trưởng" chỉ huy dàn nhạc. |
| **Scaling** | Tăng/giảm số bản chạy của một service. Horizontal = thêm bản (3 → 10); vertical = tăng RAM/CPU 1 bản. |
| **High availability (HA)** | Hệ thống "luôn luôn sống" dù 1-2 máy chết. |
| **Self-healing** | Tự sửa — service die thì tự start lại, node chết thì chuyển container sang node khác. |
| **Declarative** | Khai báo trạng thái mong muốn ("tôi muốn 3 bản chạy"), hệ thống tự lo cách đạt. |
| **Imperative** | Ra lệnh từng bước ("start container A, start container B..."). Bạn lo cách đạt. |
| **Node** | 1 máy trong cluster. Có thể có nhiều node. |
| **Pod** | Đơn vị chạy nhỏ nhất của K8s. 1 Pod = 1 (hoặc vài) container cùng chạy chung. |
| **Rolling update** | Update version mới bằng cách thay từng Pod một, không stop toàn bộ. |
| **Zero downtime deploy** | Deploy mà user không hề thấy service bị cắt. |
| **Compose** | Docker Compose, công cụ đã học trong docker-lab. Chạy nhiều container trên **1 máy**. |

## 🎭 Khi Compose hết đủ

Trong docker-lab bạn đã dùng Compose. Nó tốt. Nhưng có **3 vấn đề** không ai giải được với chỉ Compose:

### Vấn đề 1 — "Container chết lúc 2h sáng, ai start lại?"

Bạn deploy app bằng Compose trên 1 server. 2h sáng container backend crash (OOM, kernel bug, bug code). Compose có `restart: always` — nó restart. Tốt.

Nhưng nếu restart xong vẫn crash (lỗi config, dependency down)? Compose cứ restart liên tục. Service **fake alive nhưng thực chất down** hàng tiếng. Bạn ngủ, user báo lỗi sáng ra.

Hoặc: cả **server** chết (SSD hỏng, data center cháy). Compose chạy trên 1 server đó → không có cách nào tự chuyển sang server khác.

**K8s giải**: chạy 3 bản Pod trên 3 node khác nhau. 1 chết, 2 bản còn lại phục vụ. K8s tự thuê thêm bản thay thế. Nếu cả node chết, K8s chuyển Pod sang node khác. Bạn ngủ ngon.

### Vấn đề 2 — "Traffic tăng 10x, scale thế nào?"

App bạn bình thường chạy 1 bản. Flash sale: traffic 10x. Bạn muốn 10 bản.

Với Compose: SSH vào server, `docker compose scale backend=10`. Nhưng 10 bản trên **1 server** → server hết RAM, chậm cả 10 bản. Phải mua server lớn hơn. Lúc hết flash sale, server to thừa thãi → tốn tiền.

**K8s giải**:
- Horizontal scale: `kubectl scale deployment backend --replicas=10` → K8s tự spread 10 Pod qua các node trong cluster.
- **Auto-scaling**: K8s tự thấy CPU > 80% → tự tăng replica. Hết flash sale, CPU < 20% → tự giảm. Không cần SSH nửa đêm.

### Vấn đề 3 — "Update version mới mà không rớt request"

Bạn có backend v1 chạy. Deploy v2:

Với Compose: `docker compose up -d` → Compose **stop v1, start v2**. Giữa 2 bước → **service down 5-30 giây**. User gặp 502.

Hoặc: v2 bug, crash loop → service down. Rollback phải tay: thay image tag về v1, `up -d` lại, lại down.

**K8s giải**:
- **Rolling update**: K8s start v2 trước, chờ v2 healthy, mới stop v1 → **zero downtime**.
- **Readiness probe**: K8s chỉ route traffic tới Pod nào healthy. Pod đang khởi động không nhận request.
- **Rollback tức thời**: 1 lệnh `kubectl rollout undo` → về phiên bản trước.

## 🏭 Analogy mental model — **Nhà máy có giám đốc vs xưởng 1 thợ**

> [!IMPORTANT]
> **Trước (Compose)**: xưởng 1 thợ. Bạn đứng cạnh, bảo thợ "làm cái này", thợ làm. Dễ hiểu, nhưng thợ ốm là xưởng đóng cửa. Order nhiều quá cũng 1 mình làm. Đổi quy trình là phải tự tay chỉ từng bước.
>
> **Có K8s**: nhà máy 100 thợ, 10 phân xưởng, 1 giám đốc + nhiều trưởng ca.
> - Bạn đưa **bảng mô tả sản phẩm** cho giám đốc ("tôi cần 10 đơn vị sản phẩm X, luôn có sẵn")
> - Giám đốc (control plane) phân việc, theo dõi, bổ sung nhân sự khi thợ ốm, mở rộng khi order tăng
> - Khi có mẫu sản phẩm mới, giám đốc **từ từ chuyển** từ mẫu cũ sang mẫu mới, không gián đoạn giao hàng
> - Bạn chỉ **tuyên bố mong muốn**, giám đốc lo cách đạt

Cốt lõi: K8s = **bộ máy tự chủ**. Bạn khai báo "muốn gì", nó liên tục làm sao cho "thực tế = mong muốn".

```mermaid
flowchart LR
    Desired[Trạng thái mong muốn<br/>3 replica nginx<br/>+ Service expose port 80] --> Loop{Controller<br/>liên tục check:<br/>thực tế = mong muốn?}
    Actual[Trạng thái thực tế<br/>đang có 2 replica<br/>1 bản chết] --> Loop
    Loop -->|khác| Act[Hành động:<br/>start thêm 1 replica]
    Act --> Actual2[Thực tế: 3 replica]
    Actual2 --> Loop

    style Desired fill:#d4edda,stroke:#155724,color:#000
    style Actual fill:#f8d7da,stroke:#721c24,color:#000
    style Loop fill:#fff3cd,stroke:#856404,color:#000
    style Act fill:#d1ecf1,stroke:#0c5460,color:#000
    style Actual2 fill:#d4edda,stroke:#155724,color:#000
```

**Reconciliation loop** (vòng hòa giải) — thuật ngữ K8s cho vòng lặp này. Mọi thứ K8s làm quy về vòng này: so sánh mong muốn vs thực tế, hành động để làm chúng bằng nhau.

## 🏗 Kiến trúc K8s — bạn cần biết gì

Không cần hiểu sâu. Biết tên để khi debug không hoảng.

```mermaid
flowchart TB
    subgraph CP["Control Plane (giám đốc + trưởng ca)"]
        API[API Server<br/>nhận lệnh kubectl]
        ETCD[(etcd<br/>database lưu mong muốn)]
        Sched[Scheduler<br/>chọn node cho Pod mới]
        CM[Controller Manager<br/>chạy vòng reconciliation]
    end

    subgraph N1["Node 1 (thợ)"]
        K1[kubelet<br/>agent trên node]
        P1[Pod]
        P1b[Pod]
    end

    subgraph N2["Node 2 (thợ)"]
        K2[kubelet]
        P2[Pod]
    end

    You[Bạn / CI] -->|kubectl apply| API
    API --> ETCD
    ETCD -.-> CM
    CM --> Sched
    Sched -->|chỉ định| K1
    Sched -->|chỉ định| K2
    K1 --> P1
    K1 --> P1b
    K2 --> P2

    style CP fill:#d1ecf1,stroke:#0c5460,color:#000
    style N1 fill:#d4edda,stroke:#155724,color:#000
    style N2 fill:#d4edda,stroke:#155724,color:#000
```

5 component chính:
- **API Server**: cửa duy nhất vào cluster. Mọi thứ (kubectl, controller, kubelet) đều nói chuyện qua API.
- **etcd**: database (key-value) lưu trạng thái mong muốn + hiện tại.
- **Scheduler**: khi có Pod mới, chọn node phù hợp (còn RAM, không bị anti-affinity, …).
- **Controller Manager**: tập hợp các controller chạy reconciliation loop.
- **kubelet** (trên mỗi node): nhận lệnh từ API server, gọi container runtime (containerd, CRI-O) để chạy Pod.

Trên OrbStack, 1 node đóng cả 2 vai — nên bạn thấy mọi component chạy cùng chỗ.

## 🎬 Scenario — Vote App rủi ro trên Compose vs an toàn trên K8s

Nhớ Vote App ở [docker-lab module 07](https://github.com/nguyentrongoanh/docker-lab/blob/main/course/07-voting-app.vi.md)? 5 service: Vote UI, Redis, Worker, PostgreSQL, Result UI. Chạy bằng Compose.

**Trên Compose, 1 server**:
- Server down → cả app down. User vote lúc đó = mất phiếu.
- Worker crash → không ai bảo bạn, kết quả không update, user tưởng app chết.
- Flash vote 10,000 user cùng lúc → Redis + Vote UI quá tải, 1 bản không chịu nổi.
- Update Vote UI v2 → stop v1, start v2 = user mở trang trắng 10 giây.

**Trên K8s, 3 node**:
- Server 1 down → Vote UI còn 2 bản trên server 2, 3 → vẫn phục vụ. K8s tự thuê thêm bản trên node còn sống.
- Worker crash → K8s thấy CrashLoopBackOff, tự restart, báo event; sysadmin thấy ngay trên dashboard.
- Flash vote → HPA (auto-scaler) thấy CPU Vote UI > 80% → tự tăng replica 3 → 10 trong 1 phút. Hết flash, tự giảm.
- Update Vote UI v2 → rolling update: 1 Pod v2 start, healthy → stop 1 Pod v1 → repeat. User không hề biết.

Khác biệt không phải "K8s xịn hơn". Là **K8s tự làm những việc trước đây phải có người tỉnh táo trực 24/7**.

## 🚫 Khi nào KHÔNG cần K8s

Đây là phần nhiều course **không dám nói**. Nhưng với bạn:

**KHÔNG cần K8s nếu**:
- App chỉ 1-2 service, traffic ổn định (< vài nghìn req/giờ), không yêu cầu HA cao
- Team nhỏ (< 5 dev), không có DevOps riêng
- Deploy không thường xuyên (hàng tuần hoặc ít hơn)
- Budget hạn chế (K8s cluster tốn tiền infra + tốn người vận hành)

**Cho các trường hợp trên, lựa chọn tốt hơn**:
- **Docker Compose** trên 1-2 server tốt → đủ cho 90% startup
- **Serverless container** (AWS Fargate, Google Cloud Run, Fly.io) → tự scale, không cần quản cluster
- **PaaS** (Heroku, Render, Railway, Vercel) → không cần biết Docker luôn, cũng không cần K8s

> [!IMPORTANT]
> **Rule of thumb**: nếu "số giờ sysadmin bỏ ra vì K8s" > "số giờ tiết kiệm được nhờ K8s" → bạn đã over-engineer. K8s thực sự đáng khi có nhiều service, nhiều team, traffic lớn, yêu cầu HA nghiêm ngặt.

**CÓ cần K8s nếu**:
- Nhiều service (10+), nhiều team làm việc độc lập
- Traffic biến động mạnh (cần auto-scale)
- Yêu cầu uptime > 99.9% (cần self-healing + rolling update)
- Cần chạy trên multi-cloud / hybrid
- Team có infrastructure skill để vận hành

Bạn đang học K8s để **có kỹ năng**, không nhất thiết phải dùng nó cho mọi app. Tool đúng cho đúng việc.

## 📊 Bảng so sánh Compose vs K8s

| | Docker Compose | Kubernetes |
|---|---|---|
| **Scope** | 1 máy | Nhiều máy (cluster) |
| **Scaling** | Tay (`docker compose scale`) | Tự động (HPA, VPA) |
| **Self-healing** | Restart container (cùng máy) | Reschedule sang node khác |
| **Rolling update** | Không — stop + start | Có — zero downtime |
| **Multi-tenancy** | Khó — share máy | Namespace, RBAC, ResourceQuota |
| **Service discovery** | DNS trong Compose network | DNS trong Service object |
| **Networking** | Bridge, overlay (swarm) | CNI plugin (Calico, Cilium, Flannel) |
| **Storage** | Named volume local | PV/PVC + StorageClass (dynamic) |
| **Observability built-in** | `docker logs`, `docker stats` | Events, metrics server, kubectl top |
| **Setup complexity** | Thấp (1 file YAML) | Cao (cluster setup + nhiều resource) |
| **Learning curve** | 1-2 ngày | 2-3 tuần tới proficient |
| **Chi phí infra** | Rẻ (1-2 VM) | Tốn hơn (cluster: control plane + nodes) |
| **Ai dùng** | Dev, QA, small team | Mid-large companies, platform teams |

## 🧪 Lab chaos — "Compose ổn tới khi… không ổn"

Lab này **không gõ lệnh K8s** — là lab tư duy, giúp bạn "thấm" vì sao mình đang học K8s.

### Act 1 — Đứng ở vị trí DevOps 1 người của startup 30 nhân viên

Imagine: bạn là DevOps duy nhất của Supermomos (startup 30 người). Cty có 5 service đang chạy trên 2 server bằng Compose: FastAPI backend, Postgres, Redis, Celery worker, Next.js frontend.

**Tình huống**:
- Thứ Sáu 11h đêm, điện thoại reo. CTO nhắn "khách hàng ở Singapore báo trang down."
- Bạn bật laptop, SSH vào server, `docker compose ps` — thấy backend `Exited (1)`.
- `docker compose logs backend --tail 50` → OOM killed (Postgres chiếm hết RAM).
- Restart backend → OK được 5 phút → lại OOM.

**Câu hỏi**: với Compose, bạn làm gì tiếp? (viết tâm trí bạn vào Notes 1-2 phút)

> [!NOTE]
> **Thực tế**: bạn sẽ cấp thêm RAM cho server (reboot), hoặc chuyển Postgres sang server khác (phức tạp, phải reconfig app connection string). Trong lúc đó service down 30-60 phút. Nếu có K8s + multi-node: K8s thấy OOM → tự reschedule Postgres Pod sang node còn RAM. Backend tự reconnect. Bạn chỉ thấy email alert, không cần SSH.

### Act 2 — Flash sale Black Friday, traffic 20x

6h sáng BF, marketing team chạy campaign. Traffic bình thường 1,000 req/phút → 20,000 req/phút. Backend chịu không nổi, response time 500ms → 5 giây → timeout.

**Với Compose trên 2 server**: `docker compose scale backend=5` trên mỗi server → 10 bản. Nhưng:
- Postgres chỉ có 1 bản, vẫn là bottleneck
- Không có load balancer thông minh — nginx front cần reload config
- Lúc 10h sáng traffic giảm, bạn phải SSH scale xuống bằng tay. Quên = tốn tiền server rỗi.

**Với K8s + HPA**: HPA tự detect CPU > 80% → tăng replica 3 → 20. Service object load-balance request đều. Traffic giảm → tự giảm replica. Bạn **ngủ**. 

### Act 3 — Deploy v2 lúc 2h sáng không ai thấy

Bạn vừa code xong tính năng mới, muốn deploy ngay trong đêm (giờ ít user):

**Compose**: `docker compose up -d --build backend` → stop v1 start v2 → 10-30 giây downtime. 2h sáng vẫn có người mua. Họ gặp 502. Review 1 sao.

**K8s rolling update**: `kubectl apply -f deployment.yaml` (với image v2) → K8s start 1 Pod v2, chờ readiness probe → OK → stop 1 Pod v1 → repeat. Trong 2 phút, replace hết 5 Pod. User **không hề thấy gián đoạn**.

### Act 4 — Khi K8s KHÔNG xứng

Imagine ngược lại: team 3 người, 1 service đơn giản (CRUD app), traffic ổn định 100 req/giây, deploy 1 tuần 1 lần.

Dùng K8s nghĩa là:
- Setup cluster: 2-5 ngày (nếu dùng managed EKS/GKE)
- Chi phí: control plane $70/tháng + 2 node nhỏ $40 = $110/tháng (so với 1 VM Compose $20/tháng)
- Người vận hành: 20% thời gian 1 DevOps = ~$2000/tháng lương

Lợi ích: không đáng. Dùng Cloud Run hoặc 1 VM Compose. Sau 1-2 năm, nếu app lớn ra, migrate sang K8s.

> [!IMPORTANT]
> **Bài học**: K8s là tool powerful nhưng complex. Áp dụng đúng context. **"K8s là tiêu chuẩn industry"** là đúng, nhưng tiêu chuẩn không có nghĩa là "ai cũng nên dùng". Giày Nike là tiêu chuẩn chạy bộ, không phải tiêu chuẩn đi siêu thị.

### Act 5 — Reflection

Trong Notes, viết:

1. Trong 3 vấn đề Compose (self-healing, scaling, rolling update) — vấn đề nào team bạn gặp nhiều nhất?
2. Nếu team không gặp vấn đề nào trong 3 cái, bạn có nên push K8s không? Vì sao?
3. Bạn sẽ dùng K8s khi nào? Khi nào không?

Viết trôi chảy = thấm module này.

## ✅ Check — sẵn sàng cho Module 02?

- [ ] Bạn giải thích được "declarative state" bằng lời không chuyên.
- [ ] Bạn liệt kê được 3 vấn đề Compose không giải được mà K8s giải.
- [ ] Bạn hiểu control plane vs worker node (dù trên OrbStack là 1 máy).
- [ ] Bạn biết **khi nào KHÔNG cần K8s** — ít nhất 2 trường hợp.
- [ ] Bạn tra được 5 component chính (API server, etcd, scheduler, controller manager, kubelet).

Pass → Module 02 bắt đầu chạy lệnh thật.

## 📚 Đọc thêm

- [Kubernetes.io — What is Kubernetes](https://kubernetes.io/docs/concepts/overview/) — chính thức.
- Video: *"Kubernetes in 5 mins"* của VMware — tổng quan nhanh.
- Bài: [*"Scaling Postgres on Kubernetes"*](https://www.cockroachlabs.com/blog/) — vì sao DB trên K8s có nuance.
- Sách: *"Kubernetes Patterns"* của Bilgin Ibryam — pattern thực tế (sau khi học xong course này).

---

**Tiếp theo:** [Module 02 — Pod đầu tiên](02-pod-dau-tien.vi.md)
