# 3. Deployment — Self-heal, Scale, Rolling update

**Mục tiêu:** Sau module này, bạn **viết được Deployment YAML**, phân biệt được Deployment vs Pod vs ReplicaSet, tự tay thấy K8s **self-heal** (bạn delete Pod → nó tự thuê lại trong 2 giây), thực hiện được **rolling update** không downtime, rollback về version cũ bằng 1 lệnh, và debug được tình huống rolling update stuck vì image broken. Đây là module **giải 3 vấn đề** Pod đơn lẻ không giải được (chỉ ra ở cuối [Module 02](02-pod-dau-tien.vi.md)).

Module này gõ lệnh dày. Mở Terminal, verify cluster chạy (`kubectl get nodes`), rồi bắt đầu.

## 🤔 Các từ cần biết trước

| Từ | Nghĩa (plain language) |
| --- | --- |
| **Deployment** | "Nhà máy có quy trình chuẩn" quản lý nhiều Pod cùng template. Tự duy trì số lượng, tự update. |
| **ReplicaSet** | "Ca sản xuất" — object trung gian Deployment tự tạo để quản 1 version Pod. Bạn **ít khi** động tay vào. |
| **Replica** | Số bản Pod muốn có cùng lúc. `replicas: 3` = 3 Pod chạy song song. |
| **Selector** | Phần Deployment **chỉ ra** Pod nào thuộc quyền nó (match theo label). |
| **Pod template** | Khuôn tạo Pod. Thay template → Deployment tạo Pod mới. |
| **Rolling update** | Update bằng cách thay từng Pod, không stop tất cả. Zero downtime. |
| **Recreate** | Chiến lược update "stop tất cả, start tất cả". Có downtime, chỉ dùng cho migration. |
| **maxSurge** | Số Pod **thêm** tạm thời trong lúc rolling update (vượt `replicas`). |
| **maxUnavailable** | Số Pod **được phép unavailable** trong lúc rolling update. |
| **Revision** | 1 phiên bản của Deployment (1 ReplicaSet). Mỗi lần template đổi → +1 revision. |
| **Rollout** | Quá trình chuyển từ revision này sang revision khác (= rolling update). |
| **Rollback** | Quay về revision cũ. |
| **Self-healing** | Deployment tự tạo lại Pod bị thiếu (crash, node down, bị delete). |
| **Horizontal scale** | Tăng/giảm số bản (`replicas`). Vertical scale = tăng RAM/CPU 1 bản. |
| **drain** | Lệnh "sơ tán" tất cả Pod khỏi 1 node, để bảo trì node. |
| **Desired state** | Trạng thái bạn khai báo trong YAML. K8s luôn cố match "actual state" với "desired state". |

## ⚡ Vấn đề: Pod đơn thuần không đủ

Nhắc lại cuối [Module 02](02-pod-dau-tien.vi.md): Pod có **3 thiếu sót chí tử** cho production:

| Vấn đề | Pod đơn lẻ | Deployment |
|---|---|---|
| **Self-heal** (Pod chết, ai thuê lại?) | 🔴 Không — Pod biến mất vĩnh viễn | 🟢 Có — tự tạo Pod mới trong 2-5s |
| **Scale** (traffic tăng, thêm bản?) | 🔴 Phải tạo từng Pod bằng tay, tên khác nhau | 🟢 `kubectl scale --replicas=10` |
| **Rolling update** (deploy v2 zero-downtime?) | 🔴 Delete v1 → start v2 (downtime) | 🟢 Rolling update tự động, zero-downtime |

Đây là lý do **production 100% dùng Deployment, không bao giờ Pod đơn lẻ** cho service có user.

## 🏭 Analogy — Nhà máy có quy trình chuẩn vs tự tay nặn từng sản phẩm

> [!IMPORTANT]
> **Pod đơn lẻ** = bạn tự nặn **từng bát phở** bằng tay. 1 khách 1 bát. Khách đổ bát = phải tự nặn bát mới. Khách tăng = chỉ có 1 tay, không nặn kịp. Đổi công thức = phải xoá bát cũ, nặn bát mới, giữa 2 bước khách ăn gì?
>
> **Deployment** = bạn ký hợp đồng với **nhà máy phở**:
> - "Tôi muốn **luôn luôn có 3 bát phở** sẵn trên quầy" → nhà máy tự duy trì
> - Khách lấy 1 bát, nhà máy tự làm thêm 1 bát bù → **self-heal**
> - "Tăng lên 10 bát" → nhà máy tự tăng ca → **scale**
> - "Đổi sang công thức mới" → nhà máy làm **từng bát mới một, thay dần** bát cũ, luôn còn ít nhất 2 bát trên quầy → **rolling update, zero downtime**
> - "Công thức mới làm khách phàn nàn" → "quay lại công thức cũ" → nhà máy có bảng công thức lịch sử → **rollback**
>
> Bạn **chỉ khai báo mong muốn** cuối cùng. Nhà máy lo mọi thứ.

Đây là "declarative" đúng nghĩa. Bạn không ra lệnh "làm bát 1, rồi bát 2...". Bạn nói "muốn 3 bát", nhà máy tự sắp.

## 🏗 Deployment, ReplicaSet, Pod — 3 lớp phân cấp

Deployment **không trực tiếp tạo Pod**. Nó tạo **ReplicaSet**, và ReplicaSet mới tạo Pod. 3 lớp phân cấp:

```mermaid
flowchart TB
    You[Bạn] -->|kubectl apply Deployment| D[Deployment<br/>'nhà máy phở'<br/>image: nginx:1.27]
    D -->|tự tạo + quản| RS1[ReplicaSet #1<br/>'ca sản xuất v1'<br/>replicas: 3]
    RS1 -->|tạo Pod| P1[Pod nginx-abc1]
    RS1 -->|tạo Pod| P2[Pod nginx-abc2]
    RS1 -->|tạo Pod| P3[Pod nginx-abc3]

    You2[Bạn đổi image → nginx:1.28] --> D
    D -->|tạo ReplicaSet mới| RS2[ReplicaSet #2<br/>'ca sản xuất v2'<br/>replicas: 3]
    RS2 -->|tạo Pod mới| P4[Pod nginx-xyz1]
    RS2 -->|tạo Pod mới| P5[Pod nginx-xyz2]
    RS2 -->|tạo Pod mới| P6[Pod nginx-xyz3]
    D -.scale xuống 0.-> RS1

    style You fill:#d4edda,stroke:#155724,color:#000
    style You2 fill:#d4edda,stroke:#155724,color:#000
    style D fill:#d1ecf1,stroke:#0c5460,color:#000
    style RS1 fill:#fff3cd,stroke:#856404,color:#000
    style RS2 fill:#fff3cd,stroke:#856404,color:#000
    style P1 fill:#f8d7da,stroke:#721c24,color:#000
    style P2 fill:#f8d7da,stroke:#721c24,color:#000
    style P3 fill:#f8d7da,stroke:#721c24,color:#000
    style P4 fill:#d4edda,stroke:#155724,color:#000
    style P5 fill:#d4edda,stroke:#155724,color:#000
    style P6 fill:#d4edda,stroke:#155724,color:#000
```

- **Deployment** quản lý **ReplicaSet** theo thời gian (nhiều revision).
- **ReplicaSet** quản lý **Pod** của 1 version cố định.
- **Pod** chạy container.

Mỗi khi bạn đổi `spec.template` của Deployment (ví dụ đổi image tag), Deployment tạo ReplicaSet **mới**, scale ReplicaSet mới lên dần, scale ReplicaSet cũ xuống dần → đây là **rolling update**.

> [!NOTE]
> **Thực tế**: bạn chỉ viết/apply/edit **Deployment**. ReplicaSet là chi tiết implementation — `kubectl get rs` chỉ để debug hoặc hiểu rollout. Đừng tạo ReplicaSet trực tiếp.

## 🎬 Scenario — "Pod chết lúc 3h sáng, không ai thuê lại"

**WHO:** Minh, dev, deploy 1 Pod nginx bằng YAML (học Module 02) cho demo nội bộ.
**WHAT:** 3h sáng Pod crash do OOM burst (test load lệch). Không có ai self-heal.
**WHEN:** Sếp mở link lúc 9h → trang trắng → Minh bị gọi.

**Vấn đề gốc**: Minh dùng `kind: Pod` thay vì `kind: Deployment`. Khác biệt 1 từ nhưng khác biệt lớn:
- Pod chết → không ai tạo lại → service offline cho tới khi Minh `kubectl apply` bằng tay.
- Deployment với `replicas: 3` → 1 Pod chết → Deployment tự tạo Pod mới trong 2-5s → sếp không hay biết.

Trong module này, Minh sẽ viết lại manifest bằng Deployment. Lần tới Pod chết lúc 3h sáng → sáng ra chỉ thấy 1 event trong `kubectl get events`, service vẫn OK.

## 📝 Deployment YAML — mổ xẻ từng field

Tạo folder lab:

```bash
mkdir -p ~/k8s-lab-03 && cd ~/k8s-lab-03
```

File `web-deploy.yaml`:

```yaml
apiVersion: apps/v1          # Deployment thuộc API group "apps", version v1 — KHÁC Pod (core v1)
kind: Deployment             # loại resource
metadata:
  name: web                  # tên Deployment — unique trong namespace
  labels:                    # label cho Deployment object (không phải Pod)
    app: web
spec:
  replicas: 3                # số Pod muốn duy trì liên tục
  selector:                  # Deployment "chủ sở hữu" Pod nào?
    matchLabels:             # dựa trên label match chính xác
      app: web               # mọi Pod có label app=web trong namespace này
  strategy:                  # chiến lược update
    type: RollingUpdate      # (mặc định) rolling update, không downtime
    rollingUpdate:
      maxSurge: 1            # tối đa 1 Pod thêm tạm thời (tổng 3 + 1 = 4)
      maxUnavailable: 0      # 0 Pod cho phép unavailable → luôn đủ 3 phục vụ
  template:                  # KHUÔN tạo Pod — như Pod YAML nhưng không có apiVersion/kind
    metadata:
      labels:                # Pod được tạo sẽ có labels này — PHẢI MATCH selector.matchLabels
        app: web             # app=web → khớp selector trên
    spec:                    # spec của Pod (giống Module 02)
      containers:
        - name: nginx
          image: nginx:1.27-alpine   # version cố định — không dùng :latest cho production
          ports:
            - containerPort: 80
              name: http
          resources:
            requests:
              cpu: "50m"
              memory: "64Mi"
            limits:
              cpu: "200m"
              memory: "128Mi"
```

### ⚠️ Rule vàng — Selector PHẢI match Template labels

Nhìn kỹ:

```yaml
spec:
  selector:
    matchLabels:
      app: web          ← selector tìm Pod có label này
  template:
    metadata:
      labels:
        app: web        ← Pod được tạo có label này — MATCH
```

Nếu không match, K8s báo lỗi apply:
```
The Deployment "web" is invalid: spec.template.metadata.labels: Invalid value:
map[string]string{"app":"web-v2"}: `selector` does not match template `labels`
```

> [!IMPORTANT]
> **Rule vàng**: `selector.matchLabels` **PHẢI là subset** của `template.metadata.labels`. Đây là lỗi beginner phổ biến nhất. Nếu bạn thêm label mới vào template, không cần update selector (template có nhiều hơn là OK). Nhưng selector phải "tìm thấy" template.

### Khác biệt với Pod YAML

| | Pod (Module 02) | Deployment (Module này) |
|---|---|---|
| `apiVersion` | `v1` | `apps/v1` |
| `kind` | `Pod` | `Deployment` |
| Có `spec.containers[]` trực tiếp? | Có | Không — nằm trong `spec.template.spec.containers[]` |
| Có `selector`? | Không | Có — rất quan trọng |
| Có `replicas`? | Không (1 Pod) | Có |
| Có `strategy`? | Không | Có (RollingUpdate / Recreate) |

Pod YAML "phẳng" hơn. Deployment "lồng" — vì nó quản nhiều Pod.

### Apply + verify

```bash
kubectl apply -f web-deploy.yaml
# deployment.apps/web created

kubectl get deploy,rs,pods -l app=web
# NAME                   READY   UP-TO-DATE   AVAILABLE   AGE
# deployment.apps/web    3/3     3            3           15s
#
# NAME                             DESIRED   CURRENT   READY   AGE
# replicaset.apps/web-7d8f9c6b4b   3         3         3       15s
#
# NAME                        READY   STATUS    RESTARTS   AGE
# pod/web-7d8f9c6b4b-abc12    1/1     Running   0          15s
# pod/web-7d8f9c6b4b-def34    1/1     Running   0          15s
# pod/web-7d8f9c6b4b-ghi56    1/1     Running   0          15s
```

Để ý:
- 1 Deployment `web`
- 1 ReplicaSet `web-7d8f9c6b4b` (hash cuối = hash của Pod template)
- 3 Pod tên `web-<RSHash>-<RandomSuffix>` — tên tự sinh, không đặt được

> [!TIP]
> Cột `UP-TO-DATE` = số Pod đã có image mới nhất. `AVAILABLE` = số Pod ready phục vụ. Trong rolling update, 2 cột này sẽ chênh lệch tạm thời rồi khớp lại.

## 🔄 Reconciliation loop — K8s so sánh desired vs actual liên tục

Đây là nguyên lý cốt lõi K8s. Deployment là ví dụ sống động:

```mermaid
flowchart LR
    Desired[Desired:<br/>replicas=3<br/>image=nginx:1.27] --> CTRL{Deployment Controller<br/>mỗi vài giây:<br/>actual = desired?}
    Actual[Actual:<br/>đang có 2 Pod<br/>1 Pod bị delete] --> CTRL
    CTRL -->|khác: thiếu 1| Act[Hành động:<br/>tạo thêm 1 Pod<br/>từ template]
    Act --> Actual2[Actual:<br/>3 Pod đúng image]
    Actual2 --> CTRL

    style Desired fill:#d4edda,stroke:#155724,color:#000
    style Actual fill:#f8d7da,stroke:#721c24,color:#000
    style CTRL fill:#fff3cd,stroke:#856404,color:#000
    style Act fill:#d1ecf1,stroke:#0c5460,color:#000
    style Actual2 fill:#d4edda,stroke:#155724,color:#000
```

Loop này chạy **không ngừng**. Nghĩa là: dù bạn làm gì (delete Pod, Pod crash, node reboot), Deployment luôn cố đưa actual về desired.

## 🔧 Scale — tăng/giảm replica

### Cách 1 — imperative `kubectl scale`

```bash
kubectl scale deployment web --replicas=5
# deployment.apps/web scaled

kubectl get pods -l app=web
# 5 Pod sau vài giây
```

Nhanh, tiện cho ad-hoc. Nhưng **YAML file chưa update** → lần tới `apply -f web-deploy.yaml` sẽ về 3.

### Cách 2 — declarative (sửa YAML)

Edit `web-deploy.yaml`:
```yaml
  replicas: 5
```

```bash
kubectl apply -f web-deploy.yaml
# deployment.apps/web configured
```

**Production rule**: luôn dùng cách 2. YAML trong Git = source of truth. Dùng `kubectl scale` chỉ cho debug / incident response.

> [!CAUTION]
> Nếu team dùng cả 2 cách lẫn lộn → lúc CI/CD apply lại YAML, scale thủ công bị **ghi đè** → dễ sinh outage. Chọn 1 cách, team đồng thuận.

Quay về 3:

```yaml
  replicas: 3
```

```bash
kubectl apply -f web-deploy.yaml
```

## 🚑 Self-heal — delete Pod, xem phép màu

Delete 1 Pod trong Deployment:

```bash
kubectl get pods -l app=web
# web-7d8f9c6b4b-abc12   1/1   Running
# web-7d8f9c6b4b-def34   1/1   Running
# web-7d8f9c6b4b-ghi56   1/1   Running

kubectl delete pod web-7d8f9c6b4b-abc12
# pod "web-7d8f9c6b4b-abc12" deleted

kubectl get pods -l app=web
# web-7d8f9c6b4b-def34   1/1   Running
# web-7d8f9c6b4b-ghi56   1/1   Running
# web-7d8f9c6b4b-xyz99   0/1   ContainerCreating  5s   ← Pod MỚI vừa được tạo!
```

Trong vòng 2 giây, Pod mới (tên hash khác) xuất hiện. Đây là **self-heal**.

So sánh với Module 02: Pod đơn lẻ delete = biến mất vĩnh viễn. Pod của Deployment delete = tự thay thế.

> [!IMPORTANT]
> **Reconciliation loop đã làm việc**: Deployment controller thấy actual = 2, desired = 3 → tạo Pod mới. Bạn không làm gì cả. Đây là "declarative state" trong thực tế — K8s tự duy trì trạng thái bạn khai báo.

## 🚀 Rolling update — zero downtime deploy

Đây là phần "hay nhất". Giả sử bạn muốn update nginx từ `1.27-alpine` lên `1.28-alpine`.

### Chuẩn bị — mở 2 Terminal

**Terminal 1 — watch rollout realtime**:
```bash
kubectl get pods -l app=web -w
```

**Terminal 2 — thực hiện update**:

Edit `web-deploy.yaml`:
```yaml
      containers:
        - name: nginx
          image: nginx:1.28-alpine     # đổi tag
```

```bash
kubectl apply -f web-deploy.yaml
# deployment.apps/web configured
```

### Quan sát Terminal 1

```
web-7d8f9c6b4b-abc12   1/1   Running           0    5m
web-7d8f9c6b4b-def34   1/1   Running           0    5m
web-7d8f9c6b4b-ghi56   1/1   Running           0    5m
web-5f6a7b8c9d-qwe78   0/1   Pending           0    0s    ← Pod MỚI (ReplicaSet mới)
web-5f6a7b8c9d-qwe78   0/1   ContainerCreating 0    1s
web-5f6a7b8c9d-qwe78   1/1   Running           0    4s    ← Pod mới Ready
web-7d8f9c6b4b-abc12   1/1   Terminating       0    5m    ← 1 Pod cũ bị kill
web-5f6a7b8c9d-rty34   0/1   Pending           0    0s    ← Pod mới thứ 2
...
# Cứ "start 1 mới, chờ ready, kill 1 cũ" cho tới hết
```

Cuối cùng có 3 Pod mới (hash ReplicaSet mới). Không có moment nào < 3 Pod ready → **zero downtime**.

### Lệnh theo dõi rollout

```bash
kubectl rollout status deployment/web
# Waiting for deployment "web" rollout to finish: 1 out of 3 new replicas have been updated...
# Waiting for deployment "web" rollout to finish: 2 out of 3 new replicas have been updated...
# deployment "web" successfully rolled out
```

`rollout status` **block** cho tới khi rollout hoàn tất (hoặc fail). Dùng trong CI/CD để biết "deploy đã xong chưa".

### Xem lịch sử revision

```bash
kubectl rollout history deployment/web
# REVISION  CHANGE-CAUSE
# 1         <none>
# 2         <none>
```

`CHANGE-CAUSE` trống vì chưa annotate. Thêm annotation lúc apply:

```bash
kubectl annotate deployment/web kubernetes.io/change-cause="Upgrade to nginx 1.28"
```

Hoặc trong YAML:
```yaml
metadata:
  annotations:
    kubernetes.io/change-cause: "Upgrade to nginx 1.28"
```

Xem chi tiết 1 revision:
```bash
kubectl rollout history deployment/web --revision=2
```

### Rollback

Deploy v2 phát hiện bug? Rollback về v1:

```bash
kubectl rollout undo deployment/web
# deployment.apps/web rolled back
```

K8s scale ReplicaSet cũ (v1) lên, scale ReplicaSet mới (v2) xuống — ngược lại rolling update.

Rollback về revision cụ thể:
```bash
kubectl rollout undo deployment/web --to-revision=1
```

> [!TIP]
> **Mental model rollback**: K8s không "xoá Pod v2 và tạo Pod v1 mới". Nó **scale ReplicaSet v1 lên lại** (ReplicaSet v1 vẫn tồn tại, chỉ có `replicas=0`). Đó là lý do history giữ được — vì các ReplicaSet cũ vẫn ở đó dưới dạng revision.

## 🎛 Update strategy — RollingUpdate vs Recreate

### RollingUpdate (mặc định, 95% case)

```yaml
spec:
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1          # tối đa thêm 1 Pod (vượt replicas)
      maxUnavailable: 0    # 0 Pod unavailable → luôn đủ Ready
```

- `maxSurge: 1` + `maxUnavailable: 0` = **slow + safe**: luôn có đủ replicas Ready, chỉ tạm thời thêm 1. Bảo thủ nhất.
- `maxSurge: 25%` + `maxUnavailable: 25%` (default K8s) = nhanh hơn, nhưng có moment thiếu replica.
- Có thể dùng số tuyệt đối hoặc phần trăm.

### Recreate (hiếm dùng)

```yaml
spec:
  strategy:
    type: Recreate
```

K8s stop **tất cả** Pod cũ → chờ tất cả terminate → start tất cả Pod mới. **Có downtime** (thường 10-60s). Chỉ dùng khi:
- App không chịu được 2 version chạy song song (vd migration DB schema không backward compatible).
- App stateful không hỗ trợ multiple active instances (vd 1 process ghi file).

> [!WARNING]
> **Đừng dùng Recreate** cho web service bình thường. Luôn RollingUpdate. Recreate = quay lại Compose-style, mất lợi thế lớn nhất của K8s.

## 🎬 Scenario — "Deploy v2 lúc 2h sáng, chuyện gì xảy ra với user online?"

**WHO:** Linh, DevOps lead team e-commerce, deploy image `checkout:v2` cho Deployment 10 replica.
**WHAT:** Muốn update zero downtime — không ai đang mua hàng gặp lỗi 502.
**WHEN:** 2h sáng, traffic thấp nhưng vẫn có ~50 user Đông Nam Á online.

Với `strategy: RollingUpdate`, `maxSurge: 1, maxUnavailable: 0`:
- Lúc 2h00m00s: 10 Pod v1 Running, nhận hết traffic.
- Lúc 2h00m02s: Deployment tạo 1 Pod v2 (tổng 11 — maxSurge=1). Pod v2 đang `ContainerCreating`.
- Lúc 2h00m07s: Pod v2 Ready → kube-proxy thêm vào Service endpoints → nhận 1/11 traffic. Deployment kill 1 Pod v1 (giờ còn 10 — 9 v1 + 1 v2).
- Lặp... sau ~70s: 10 Pod v2 Running, 0 Pod v1.

Suốt quá trình: **luôn có ≥ 10 Pod Ready** (maxUnavailable=0). Service load-balance request qua các Pod Ready. User không gặp 502. 50 user online hoàn thành checkout bình thường.

Nếu Linh set `maxUnavailable: 25%` → có moment chỉ còn 7-8 Pod Ready → nếu traffic burst vào lúc đó, latency tăng nhưng vẫn không lỗi. Trade-off: rollout nhanh hơn, buffer capacity thấp hơn.

## 🚑 Rolling update stuck — `describe` + `rollout status`

Thường xảy ra khi image mới crash startup. K8s không kill Pod cũ cho tới khi Pod mới Ready → rollout stuck ở "1/3 updated".

Pattern debug:

```bash
kubectl rollout status deployment/web
# Waiting for deployment "web" rollout to finish: 1 out of 3 new replicas have been updated...
# (stuck here lâu...)

# Terminal khác:
kubectl get pods -l app=web
# web-OLD-abc12   1/1   Running             5m
# web-OLD-def34   1/1   Running             5m
# web-OLD-ghi56   1/1   Running             5m
# web-NEW-qwe99   0/1   CrashLoopBackOff    2m   ← đây!

kubectl describe pod web-NEW-qwe99
# Events: ... (xem lý do crash)
kubectl logs web-NEW-qwe99 --previous
# (xem app log crash)
```

Fix: hoặc rollback (`undo`), hoặc fix image rồi apply lại.

## 🧰 Cheat sheet lệnh module

| Việc | Lệnh |
|---|---|
| Apply Deployment | `kubectl apply -f web-deploy.yaml` |
| Xem Deployment | `kubectl get deploy` |
| Xem Deploy + RS + Pods | `kubectl get deploy,rs,pods -l app=web` |
| Describe Deployment | `kubectl describe deploy web` |
| Scale (imperative) | `kubectl scale deploy web --replicas=5` |
| Theo dõi rollout | `kubectl rollout status deploy/web` |
| Lịch sử rollout | `kubectl rollout history deploy/web` |
| Rollback về revision trước | `kubectl rollout undo deploy/web` |
| Rollback về revision cụ thể | `kubectl rollout undo deploy/web --to-revision=2` |
| Restart (recreate all Pods) | `kubectl rollout restart deploy/web` |
| Edit YAML sống | `kubectl edit deploy web` (không khuyến khích trong prod) |
| Xoá Deployment | `kubectl delete deploy web` (cũng xoá hết RS + Pods) |

## 🧪 Lab chaos — "Deploy v1, v2, bug v3, rollback, self-heal"

Tình huống: bạn deploy nginx cho team. Qua 7 Act, bạn trải qua mọi event thường gặp.

### Act 1 — Deploy 3 bản đầu tiên (bình yên)

```bash
mkdir -p ~/k8s-lab-03 && cd ~/k8s-lab-03
```

Tạo `web-deploy.yaml` (copy từ phần "Deployment YAML" ở trên, giữ `image: nginx:1.27-alpine`).

```bash
kubectl apply -f web-deploy.yaml
kubectl rollout status deploy/web
# deployment "web" successfully rolled out

kubectl get deploy,rs,pods -l app=web
# deploy/web          3/3 Ready
# replicaset/web-RS1  3/3
# 3 Pod Running
```

🟢 Baseline ổn. Ghi nhớ hash ReplicaSet — sẽ đối chiếu sau.

### Act 2 — Self-heal demo

Mở Terminal 2:
```bash
kubectl get pods -l app=web -w
```

Terminal 1:
```bash
kubectl delete pod -l app=web --field-selector=status.phase=Running | head -1
# (xoá 1 Pod ngẫu nhiên)
```

Hoặc chọn 1 Pod:
```bash
POD=$(kubectl get pods -l app=web -o name | head -1)
kubectl delete $POD
```

Trong Terminal 2 bạn thấy:
```
web-RS1-xxx   1/1   Terminating
web-RS1-yyy   0/1   Pending
web-RS1-yyy   0/1   ContainerCreating
web-RS1-yyy   1/1   Running             ← tự thuê lại!
```

Trong 2-5 giây, Pod mới xuất hiện (cùng hash RS cũ, suffix mới). Deployment đã self-heal.

### Act 3 — Scale lên, scale xuống

```bash
kubectl scale deploy web --replicas=5
kubectl get pods -l app=web
# 5 Pod sau vài giây

kubectl scale deploy web --replicas=2
kubectl get pods -l app=web
# 2 Pod (3 Pod đã bị delete)
```

Nhận xét: `scale up` tạo Pod mới. `scale down` **giết Pod** (gửi SIGTERM, chờ `terminationGracePeriodSeconds` = mặc định 30s).

> [!TIP]
> Trong production, app cần **handle SIGTERM** để shutdown gracefully (close connections, flush buffers). K8s mặc định chờ 30s mới SIGKILL. Nếu app ignore SIGTERM → bị kill cứng = có thể drop request đang xử lý. Khái niệm "preStop hook" sẽ ở module probe.

Quay về 3:
```bash
kubectl scale deploy web --replicas=3
```

### Act 4 — Rolling update v1 → v2 (zero downtime)

Terminal 2 vẫn chạy `-w`. Terminal 3 bắt một "smoke test" liên tục:

```bash
# Tạm bộ test: port-forward để truy cập service (hack dùng tạm, Service đúng ở Module 04)
POD=$(kubectl get pods -l app=web -o name | head -1)
kubectl port-forward $POD 8080:80 &
# Mở Terminal 4
while true; do curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:8080; sleep 1; done
```

> Lưu ý: port-forward tới 1 Pod cụ thể — Pod đó bị delete thì port-forward die. Tạm chấp nhận cho demo. Service ở Module 04 sẽ giải vấn đề này.

Terminal 1 — update image:

Edit `web-deploy.yaml`:
```yaml
      containers:
        - name: nginx
          image: nginx:1.28-alpine     # 1.27 → 1.28
```

```bash
kubectl apply -f web-deploy.yaml
kubectl rollout status deploy/web
# deployment "web" successfully rolled out
```

Terminal 2 thấy rolling update từng Pod. Terminal 4 vẫn **200 liên tục** (hoặc chỉ 1 mẫu 000 nếu port-forward đứt — dùng Service ở Module 04 sẽ không còn vấn đề này).

```bash
kubectl get rs -l app=web
# web-RS1  0  0  0  (ReplicaSet cũ, scale xuống 0)
# web-RS2  3  3  3  (ReplicaSet mới, scale lên 3)
```

ReplicaSet cũ **vẫn tồn tại** với `replicas=0` — đó là tài sản để rollback.

### Act 5 — Deploy image bug, rollout stuck

Edit `web-deploy.yaml`:
```yaml
      image: nginx:1.28-boomfail-nonexistent     # tag không tồn tại
```

Apply:
```bash
kubectl apply -f web-deploy.yaml
kubectl rollout status deploy/web --timeout=60s
# Waiting for deployment "web" rollout to finish: 1 out of 3 new replicas have been updated...
# error: timed out waiting for the condition
```

Rollout **stuck**. Kiểm tra:

```bash
kubectl get pods -l app=web
# web-RS2-xxx   1/1   Running             10m    (v1.28 — Pod CŨ của revision trước)
# web-RS2-yyy   1/1   Running             10m
# web-RS2-zzz   1/1   Running             10m
# web-RS3-qqq   0/1   ImagePullBackOff    2m     (v1.28-boomfail — Pod MỚI fail)
```

K8s đã tạo 1 Pod mới (maxSurge=1), Pod đó stuck ImagePullBackOff, nên **không kill Pod cũ** → service vẫn chạy 3/3. Đây là vì bạn set `maxUnavailable: 0`.

```bash
kubectl describe pod web-RS3-qqq | tail -15
# Events: ... Failed to pull image "nginx:1.28-boomfail-nonexistent": not found
```

**Cứu**: rollback về revision trước:

```bash
kubectl rollout undo deploy/web
# deployment.apps/web rolled back

kubectl rollout status deploy/web
# deployment "web" successfully rolled out

kubectl get pods -l app=web
# 3 Pod Running — ReplicaSet v1.28 cũ được scale lại
```

> [!IMPORTANT]
> **Bài học**: `maxUnavailable: 0` là "safety net" — image mới broken thì service vẫn ổn, bạn có thời gian rollback. Trade-off: rollout chậm hơn (phải chờ từng Pod). Với app traffic cao, luôn set `maxUnavailable: 0`.

Sửa YAML về `nginx:1.28-alpine`, apply lại để clean state.

### Act 6 — Hierarchy visualize

Xem toàn bộ cây:
```bash
kubectl get deploy,rs,pods -l app=web
# deployment.apps/web           3/3 Ready
# replicaset.apps/web-RS1       0   (revision 1, nginx:1.27-alpine — giữ cho rollback)
# replicaset.apps/web-RS2       3   (revision 2, nginx:1.28-alpine — active)
# replicaset.apps/web-RS3       0   (revision 3, boomfail — giữ)
# 3 Pod có hash web-RS2-...
```

ReplicaSet cũ giữ bao nhiêu revision? Mặc định **10**. Cấu hình:
```yaml
spec:
  revisionHistoryLimit: 5     # chỉ giữ 5 revision gần nhất
```

### Act 7 — Dọn dẹp + Reflection

Dọn:
```bash
kubectl delete -f web-deploy.yaml
# deployment.apps/web deleted

kubectl get deploy,rs,pods -l app=web
# No resources found.
```

Delete Deployment cascade → RS + Pods cũng mất.

Reflection — viết trong Notes:

1. Delete 1 Pod của Deployment — K8s làm gì? Mất bao lâu để service full capacity lại?
2. Nếu `maxUnavailable` = 1 thay vì 0, trong Act 5 chuyện gì xảy ra khác?
3. Tại sao ReplicaSet cũ `replicas=0` vẫn phải giữ lại? Lợi ích?
4. Giải thích "rolling update" bằng ngôn ngữ nhà phở ở đầu module, cho người chưa biết K8s hiểu.
5. Khi nào bạn chọn `Recreate` thay `RollingUpdate`?

## 🚫 Pitfalls thường gặp

### Pitfall 1 — Đổi selector sau khi Deployment tạo

```yaml
spec:
  selector:
    matchLabels:
      app: web          ← sau khi apply, đổi thành app: web-v2
```

K8s báo lỗi:
```
field is immutable
```

**Selector là immutable**. Muốn đổi → phải delete + recreate Deployment. Lý do: nếu đổi được, ReplicaSet cũ "mồ côi" (không ai own nữa), gây confusion.

### Pitfall 2 — `kubectl delete pod` của Pod thuộc Deployment để "restart"

Pod tự được tạo lại (self-heal) nhưng **có downtime vài giây** cho Pod đó. Cách đúng để restart tất cả Pod:
```bash
kubectl rollout restart deploy/web
```

Lệnh này tạo ReplicaSet mới (giống hệt template) và rolling update → zero downtime.

### Pitfall 3 — `:latest` tag

```yaml
      image: nginx:latest    # ❌ KHÔNG
```

`:latest` nghĩa "bản mới nhất lúc pull". Mỗi node pull khác thời điểm = version khác nhau. Không reproducible. Dùng tag cụ thể: `nginx:1.28-alpine`, hoặc tốt hơn digest: `nginx@sha256:abc...`.

### Pitfall 4 — Thiếu `resources.requests`

Không set `requests` → scheduler không biết Pod cần bao nhiêu → có thể đặt Pod vào node không đủ → OOM. Luôn set `requests` + `limits`.

## ✅ Check — sẵn sàng cho Module 04?

- [ ] Bạn viết được Deployment YAML không copy-paste, với selector/template labels match đúng.
- [ ] Bạn giải thích được 3 lớp Deployment → ReplicaSet → Pod và vai trò mỗi lớp.
- [ ] Bạn tự tay chứng kiến self-heal (delete Pod → 2s sau Pod mới).
- [ ] Bạn thực hiện được rolling update, theo dõi bằng `rollout status`, hiểu `maxSurge`/`maxUnavailable`.
- [ ] Bạn rollback bằng `rollout undo` được, và hiểu tại sao ReplicaSet cũ giữ lại.
- [ ] Bạn biết khi nào dùng `Recreate` (hiếm) vs `RollingUpdate` (mặc định).
- [ ] Bạn biết `kubectl rollout restart` khác gì `kubectl delete pod`.
- [ ] Bạn hiểu **rule vàng**: `selector.matchLabels` ⊆ `template.metadata.labels`.

Pass hết → [Module 04 — Service & DNS](04-service-va-dns.vi.md) sẽ giải vấn đề "làm sao khách tìm thấy 3 Pod khi IP Pod thay đổi liên tục".

## 📚 Đọc thêm

- [Kubernetes.io — Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/) — chính thức.
- [Kubernetes.io — ReplicaSet](https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/) — chi tiết lớp giữa.
- [Rolling update strategy](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#rolling-update-deployment) — mọi tuỳ chọn `maxSurge`/`maxUnavailable`.
- [kubectl rollout reference](https://kubernetes.io/docs/reference/generated/kubectl/kubectl-commands#rollout) — mọi subcommand rollout.
- Bài blog: [*Kubernetes Deployment Strategies*](https://blog.container-solutions.com/kubernetes-deployment-strategies) — so sánh RollingUpdate, Recreate, Blue/Green, Canary.

---

**Tiếp theo:** [Module 04 — Service & DNS](04-service-va-dns.vi.md)
