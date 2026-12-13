# 9. Debug Pod — Nhìn trước khi chạm

**Mục tiêu:** Sau module này, bạn **không hoảng** khi thấy Pod đỏ. Bạn có một **framework chẩn đoán có thứ tự** (`get → describe → logs → events → exec`), biết 5 trạng thái Pod cần debug và phương pháp xử lý từng trạng thái, dùng được công cụ hiện đại `kubectl debug` (ephemeral container) cho cả Pod distroless. Bạn áp dụng tư duy "giả thuyết có thể bác bỏ" đã học ở [docker-lab module 08](https://github.com/nguyentrongoanh/docker-lab/blob/main/course/08-troubleshooting.vi.md) vào môi trường K8s.

Đây là module **"survival skill"** — mọi thứ phía trước sẽ hỏng, module này dạy cách sống sót.

## 🤔 Các từ cần biết trước

| Từ | Nghĩa (plain language) |
| --- | --- |
| **Phase** | Trạng thái vòng đời Pod: `Pending`, `Running`, `Succeeded`, `Failed`, `Unknown`. |
| **Conditions** | Các flag chi tiết hơn Phase: `PodScheduled`, `ContainersReady`, `Ready`, `Initialized`. |
| **Events** | Sự kiện K8s ghi log về Pod (schedule, pull image, probe fail…). Hạn sử dụng ~1h. |
| **CrashLoopBackOff** | Container start → crash → start → crash. K8s "chờ lâu hơn" mỗi lần (exponential backoff). |
| **ImagePullBackOff** | Pull image fail lặp lại. Thường do image name sai hoặc registry auth. |
| **OOMKilled** | Container bị kernel giết vì vượt memory limit. |
| **Ephemeral container** | Container "tạm" K8s inject vào Pod đang chạy để debug. Không restart Pod. |
| **Distroless** | Image tối giản (không có `sh`, `curl`, `ps`…). Secure nhưng khó debug nếu không có ephemeral. |
| **Readiness probe** | Check "Pod sẵn sàng nhận traffic chưa". Fail → Service **loại Pod khỏi endpoints**. |
| **Liveness probe** | Check "Pod còn sống không". Fail → K8s **restart container**. |
| **Endpoints** | Danh sách IP:port mà Service đang route tới. `kubectl get endpoints <service>`. |
| **DNS in cluster** | Pod resolve tên Service qua CoreDNS (Pod `coredns` trong `kube-system`). |

## 🏥 Analogy cốt lõi — **Debug Pod = đi khám bệnh**

> [!IMPORTANT]
> **Quy tắc vàng: NHÌN TRƯỚC KHI CHẠM.** Bác sĩ giỏi không "thử thuốc random". Họ **khám tuần tự**: hỏi triệu chứng (get), xem lịch sử (describe/events), đọc xét nghiệm (logs), khám trực tiếp (exec), rồi **mới** chẩn đoán và kê đơn.
>
> Debug Pod cũng vậy — tuyệt đối **không** `kubectl delete pod` ngay khi thấy đỏ. Pod đã chết mang theo bằng chứng. Logs mất, events bay sau 1h, state không còn để `describe`. Giống bác sĩ phá xác trước khi giải phẫu.

5 bước khám bệnh cho Pod:

1. **`kubectl get pod`** — "triệu chứng tổng quát" (STATUS, READY, RESTARTS).
2. **`kubectl describe pod`** — "hồ sơ bệnh án" (Events, Conditions, Containers.State, Volumes).
3. **`kubectl logs`** — "lời bệnh nhân nói trước khi hôn mê" (stdout/stderr app).
4. **`kubectl get events`** — "camera giám sát phòng bệnh" (ai làm gì khi nào).
5. **`kubectl exec`** / **`kubectl debug`** — "khám trực tiếp, chọc kim" (vào Pod nhìn tận mắt).

Luôn **đi theo thứ tự này**. Bỏ bước = đoán mò = thêm thời gian.

## 🎬 Scenario — "3h sáng, PagerDuty réo"

**WHO**: Bạn, SRE on-call của Supermomos.
**WHAT**: Alert "checkout-service down, error rate 100%".
**WHEN**: 3h sáng thứ Bảy. Marketing đang chạy flash sale, 2000 req/phút.

Bạn mở laptop. Dev đã đi ngủ. Bạn có 5 phút trước khi CTO nhắn.

```bash
kubectl get pods -n prod -l app=checkout
# NAME                        READY   STATUS             RESTARTS   AGE
# checkout-7d9f8-abc12        0/1     CrashLoopBackOff   8          12m
# checkout-7d9f8-xyz99        0/1     CrashLoopBackOff   8          12m
# checkout-7d9f8-qwe34        0/1     CrashLoopBackOff   8          12m
```

3 Pod cùng crash loop. Deploy cách đây 12 phút. **Giả thuyết đầu tiên**: deploy gần đây gây regression. Nhưng đừng vội rollback — rollback xong mà không hiểu lỗi, nửa tiếng sau có người tái deploy lại, same shit.

**Cách tiếp cận đúng**: tuân thủ framework. `describe` xem Events. `logs --previous` xem lỗi lần crash trước. Hypothesize. Xác minh. **Rồi mới** rollback nếu đúng.

Module này dạy bạn làm 5 phút đó không panic.

## 🌡 5 trạng thái Pod cần biết debug

Mỗi trạng thái **triệu chứng khác nhau** → **đi hướng khác nhau**. Học thuộc bảng này.

| STATUS | Nghĩa | Nguyên nhân phổ biến | Lệnh chẩn đoán đầu tiên |
| --- | --- | --- | --- |
| **Pending** | Chưa schedule được lên node | Node hết resource, taint/toleration, affinity, PVC chưa bound | `kubectl describe pod` → Events "FailedScheduling" |
| **ContainerCreating** | Scheduled rồi nhưng container chưa start | PVC chưa bound, Secret/ConfigMap thiếu, image pull chậm, CNI chậm | `kubectl describe pod` → Events |
| **ImagePullBackOff / ErrImagePull** | Không pull được image | Image name sai, tag không tồn tại, registry auth fail, network | `kubectl describe pod` → Events "Failed to pull image" |
| **CrashLoopBackOff** | Container start → exit → restart lặp | App crash ngay khi start (env sai, config lỗi, dependency down, OOM) | `kubectl logs --previous` |
| **Running nhưng 0/1 Ready** | Container alive nhưng chưa pass readiness | Probe URL sai, app chưa warm, dependency chưa sẵn, probe quá chặt | `kubectl describe` → Conditions + `logs` |

### 1) Pending — "chưa có chỗ ngồi"

```bash
kubectl get pod my-pod
# NAME     READY   STATUS    RESTARTS   AGE
# my-pod   0/1     Pending   0          5m

kubectl describe pod my-pod
# ...
# Events:
#   Type     Reason            Age   From               Message
#   ----     ------            ----  ----               -------
#   Warning  FailedScheduling  2m    default-scheduler  0/1 nodes are available: 1 Insufficient memory. preemption: 0/1 nodes are available: 1 No preemption victims found for incoming pod.
```

Đọc Events: **"1 Insufficient memory"** → node không đủ RAM cho resource request của Pod.

**3 nguyên nhân Pending** hay gặp:
- **Insufficient CPU/memory**: Pod request > node capacity. Giảm request, hoặc thêm node (`kubectl get nodes`).
- **No nodes match selector/affinity**: Pod có `nodeSelector` hoặc `nodeAffinity` không khớp node nào. `kubectl get nodes --show-labels` xem labels node.
- **PVC chưa bound**: Pod mount PVC, PVC chưa có PV phù hợp. `kubectl get pvc` xem STATUS.

### 2) ContainerCreating — "có chỗ ngồi nhưng bàn chưa dọn"

```bash
kubectl get pod my-pod
# NAME     READY   STATUS              AGE
# my-pod   0/1     ContainerCreating   3m    ← stuck 3 phút là bất thường
```

ContainerCreating stuck > 30 giây = có vấn đề. `describe`:

```bash
kubectl describe pod my-pod
# ...
# Events:
#   Warning  FailedMount  2m   kubelet  MountVolume.SetUp failed for volume "data" : secret "db-secret" not found
```

Case trên: Pod mount Secret `db-secret`, Secret không tồn tại. Tạo Secret hoặc sửa reference.

Các case khác:
- `ImagePullBackOff` sẽ chuyển sang STATUS riêng (xem mục 3).
- `FailedMount PVC` → PVC chưa bound → `kubectl get pvc` + xem StorageClass.
- Image rất lớn (>1GB) → chờ 1-2 phút là bình thường. `kubectl describe` xem event "Pulling image".

### 3) ImagePullBackOff / ErrImagePull — "thiếu hàng từ kho"

```bash
kubectl get pod my-pod
# NAME     READY   STATUS             RESTARTS   AGE
# my-pod   0/1     ImagePullBackOff   0          1m

kubectl describe pod my-pod
# ...
# Events:
#   Warning  Failed  30s  kubelet  Failed to pull image "my-registry/app:v99": rpc error: code = NotFound desc = manifest for my-registry/app:v99 not found
```

Đọc kỹ error message. **4 nguyên nhân** chính:

| Message | Nguyên nhân | Fix |
| --- | --- | --- |
| `manifest ... not found` | Tag không tồn tại trong registry | Check lại tag, dùng `:latest` thử |
| `unauthorized` / `authentication required` | Registry cần auth | Tạo `imagePullSecret`, gắn vào Pod/SA |
| `connection refused` / `timeout` | Network không tới được registry | Check node network, DNS, proxy |
| `pull access denied` | Image private, không có quyền | Check `imagePullSecret` + membership |

> [!TIP]
> Phân biệt `ErrImagePull` (vừa fail lần đầu) vs `ImagePullBackOff` (fail nhiều lần, K8s chờ lâu hơn). Về bản chất là 1 — fix xong K8s tự retry. Không cần delete Pod.

### 4) CrashLoopBackOff — "sống 2 giây rồi chết"

```bash
kubectl get pod my-pod
# NAME     READY   STATUS             RESTARTS   AGE
# my-pod   0/1     CrashLoopBackOff   5          3m    ← RESTARTS tăng dần
```

RESTARTS tăng = container start rồi chết. K8s dùng exponential backoff: lần 1 chờ 10s, lần 2 20s, lần 3 40s... tới max 5 phút.

**Bước 1 — Xem log lần crash trước (quan trọng nhất)**:

```bash
kubectl logs my-pod --previous
# Traceback (most recent call last):
#   File "app.py", line 3, in <module>
#     import redis
# ModuleNotFoundError: No module named 'redis'
```

`--previous` = log của **lần chạy trước** (đã crash). Container hiện tại có thể chưa kịp log gì → `logs` không `--previous` sẽ trống.

**Bước 2 — Nếu không có log (container chết ngay khi start)**:

```bash
kubectl describe pod my-pod
# ...
# Containers:
#   app:
#     State:          Waiting
#       Reason:       CrashLoopBackOff
#     Last State:     Terminated
#       Reason:       OOMKilled           ← Last State cho biết tại sao
#       Exit Code:    137
#       Started:      Mon, 13 Dec 2026 03:12:10 +0700
#       Finished:     Mon, 13 Dec 2026 03:12:11 +0700
```

`Last State` = state lần chạy trước. `Reason: OOMKilled` + `Exit Code: 137` = container bị kernel giết do vượt memory limit.

**Common CrashLoopBackOff causes**:
- Env var thiếu → app `KeyError` → exit → `--previous` log chỉ rõ.
- Config file sai syntax → exit → log.
- Dependency chưa ready (DB down, Redis down) → app exit vì connect fail → log.
- OOMKilled → `describe` Last State → **tăng memory limit** hoặc fix memory leak.
- CMD/entrypoint sai → exit 127 (command not found) → log hoặc describe.

### 5) Running nhưng 0/1 Ready — "sống nhưng chưa sẵn sàng"

```bash
kubectl get pod my-pod
# NAME     READY   STATUS    RESTARTS   AGE
# my-pod   0/1     Running   0          2m      ← Running nhưng 0/1
```

Container process đang chạy (`ps` thấy app). Nhưng **readiness probe fail** → Service không route traffic tới Pod này.

```bash
kubectl describe pod my-pod
# ...
# Conditions:
#   Type              Status
#   PodScheduled      True
#   Initialized       True
#   ContainersReady   False       ← đây
#   Ready             False       ← đây
# ...
# Events:
#   Warning  Unhealthy  10s (x5 over 50s)  kubelet  Readiness probe failed: Get "http://10.244.0.5:8080/health": connection refused
```

Readiness probe fail. 3 lý do phổ biến:

- **Probe URL sai**: `/health` vs `/healthz` vs `/_health` — mỗi framework khác nhau. Check app docs.
- **App chưa warm up**: Java apps, large models → tăng `initialDelaySeconds`.
- **Dependency chưa sẵn**: app health check phụ thuộc DB, DB chưa connect được → app trả 503 → probe fail → forever 0/1.

Fix: `kubectl exec` vào Pod, `curl localhost:<port>/<path>` → thấy response gì → chỉnh probe hoặc fix app.

## 🧰 5 lệnh toolbox

### 1) `kubectl get` — "chụp X-quang tổng quan"

```bash
kubectl get pods                               # namespace hiện tại
kubectl get pods -A                            # all namespaces
kubectl get pods -o wide                       # thêm NODE, IP
kubectl get pods -l app=checkout               # filter theo label
kubectl get pods --field-selector=status.phase=Pending   # filter Pending
kubectl get pods --watch                       # stream (giống tail -f)
kubectl get pods -o yaml my-pod                # full YAML (dài, dùng khi cần)
```

Flag quan trọng:
- `-o wide` — thêm cột NODE (xem Pod ở node nào), IP (xem IP Pod).
- `-l <selector>` — filter theo label. `app=checkout,version=v2`.
- `--watch` — theo dõi real-time. `Ctrl+C` để dừng.

### 2) `kubectl describe` — "hồ sơ bệnh án đầy đủ"

```bash
kubectl describe pod my-pod
```

Output dài. **4 section quan trọng, đọc từ dưới lên**:

1. **Events** (cuối output) — **MOST IMPORTANT**. Ai làm gì với Pod gần đây (schedule, pull, probe fail, OOM).
2. **Containers → State / Last State** — container đang ở state gì, lần trước chết vì sao.
3. **Conditions** — PodScheduled / Initialized / ContainersReady / Ready. Thấy `False` ở đâu → biết chỗ fail.
4. **Volumes** — mount gì, từ nguồn nào (ConfigMap, Secret, PVC). Nếu "Volumes: (none)" khi bạn nghĩ có mount → YAML sai.

> [!CAUTION]
> `describe` chỉ giữ Events gần đây (~1h). Pod lỗi 3 tiếng rồi describe sẽ không thấy event gốc. Đó là lý do phải **phản ứng sớm**, không để qua đêm.

### 3) `kubectl logs` — "lời Pod nói"

```bash
kubectl logs my-pod                            # stdout/stderr app
kubectl logs my-pod -f                         # follow (giống tail -f)
kubectl logs my-pod --previous                 # log lần chạy TRƯỚC (quan trọng cho CrashLoop)
kubectl logs my-pod -c sidecar                 # multi-container: chọn container
kubectl logs my-pod --tail=100                 # 100 dòng cuối
kubectl logs my-pod --since=10m                # 10 phút qua
kubectl logs my-pod --timestamps               # thêm timestamp mỗi dòng
kubectl logs -l app=checkout --tail=50         # log TẤT CẢ Pod có label app=checkout
```

> [!IMPORTANT]
> **`--previous` là bạn thân nhất khi CrashLoop**. Container hiện tại vừa start → chưa log gì → bạn thấy trống. Thêm `--previous` → log lần chết trước → thường là stack trace đầy đủ.

### 4) `kubectl get events` — "camera giám sát cluster"

```bash
kubectl get events --sort-by='.lastTimestamp'           # toàn cluster, sort theo time
kubectl get events --field-selector involvedObject.name=my-pod   # chỉ events của 1 Pod
kubectl get events -n prod --watch                      # stream real-time
kubectl get events --field-selector type=Warning        # chỉ Warning
```

Events = log của K8s **về** Pod (không phải log của app). Events kể:
- "Scheduled Pod lên node X"
- "Pulled image latest"
- "Created container"
- "Readiness probe failed 3 lần"
- "Killing container because of OOM"

Rất hữu ích khi `describe` không đủ hoặc cần nhìn tổng thể cluster.

### 5) `kubectl exec` — "vào Pod khám trực tiếp"

```bash
kubectl exec -it my-pod -- sh                  # vào shell
kubectl exec -it my-pod -c sidecar -- sh       # multi-container: chọn container
kubectl exec my-pod -- env | grep DB           # chạy lệnh không cần -it
kubectl exec my-pod -- cat /etc/resolv.conf    # xem DNS config Pod
kubectl exec my-pod -- nslookup backend        # test DNS từ Pod
kubectl exec my-pod -- curl -v http://backend/health   # test kết nối tới service khác
```

Dùng khi:
- Container đang Running.
- Cần test DNS, kết nối từ chính Pod.
- Cần xem file config thực tế trong Pod (có thể khác YAML do template, mount).

> [!CAUTION]
> `exec` **không dùng được** cho Pod đã Exited/CrashLoop (vì không có container đang chạy). Dùng `logs --previous` hoặc `kubectl debug` (xem phần sau).

## 💉 `kubectl debug` — ephemeral container (K8s 1.20+)

Vấn đề: Pod của bạn chạy image distroless (không có `sh`, `curl`, `nslookup`). `exec` vô dụng.

Giải pháp: **ephemeral container** — K8s inject thêm container tạm vào Pod đang chạy, với image **có đầy đủ tool** (nicolaka/netshoot, busybox).

```bash
kubectl debug my-pod -it --image=nicolaka/netshoot --target=my-container
# Defaulting debug container name to debugger-abc12.
# If you don't see a command prompt, try pressing enter.
# netshoot ~ #
```

Giải thích:
- `--image=nicolaka/netshoot` = image debug có sẵn `curl`, `dig`, `tcpdump`, `nmap`, `jq`, `ping`...
- `--target=my-container` = share process namespace với container app, cho phép `ps aux` thấy process app.
- Container debug này **không restart Pod** — Pod vẫn Running, không mất state.

Trong netshoot:
```sh
~ # ps aux                        # thấy process app
~ # curl localhost:8080/health    # test app từ bên trong
~ # dig backend.default.svc       # test DNS
~ # tcpdump -i any port 80        # capture network
```

Thoát: `exit`. Ephemeral container **ở lại** trong Pod (K8s không xoá). Nếu muốn thoát hẳn và bỏ debug container, phải delete Pod.

### Debug node

Cần vào node (xem kernel log, check disk, inspect kubelet)?

```bash
kubectl debug node/my-node -it --image=ubuntu
# tạo 1 Pod đặc biệt mount host filesystem vào /host
root@node-debugger:/# chroot /host
root@my-node:/# journalctl -u kubelet --since "10 min ago"    # xem kubelet log
root@my-node:/# df -h /var/lib/kubelet                         # check disk
```

Hữu ích khi nghi node có vấn đề (disk full, kubelet crash). Cần RBAC permission (xem [Module 11](11-rbac-va-serviceaccount.vi.md)).

> [!NOTE]
> `kubectl debug` là **cách modern** để debug. Trước K8s 1.20 phải `exec` hoặc "sidecar hack". Giờ chuẩn luôn. Prod thường dùng distroless image → `kubectl debug` là bắt buộc.

## 🔥 Pattern hỏng + chẩn đoán phổ biến

### Pattern A — "Ingress trả 503, Pod đang Running"

```mermaid
flowchart TD
    I[Ingress trả 503] --> Q1{Service có endpoints?}
    Q1 -->|Không| F1[kubectl get endpoints<br/>→ selector Service không khớp Pod labels]
    Q1 -->|Có| Q2{Pod Ready?}
    Q2 -->|0/1| F2[Readiness probe fail<br/>→ describe + logs]
    Q2 -->|1/1| Q3{Curl từ Pod khác được không?}
    Q3 -->|Không| F3[NetworkPolicy chặn<br/>hoặc port sai trong Service]
    Q3 -->|Có| F4[Ingress rules sai<br/>→ kubectl describe ingress]

    style I fill:#f8d7da,stroke:#721c24,color:#000
    style F1 fill:#fff3cd,stroke:#856404,color:#000
    style F2 fill:#fff3cd,stroke:#856404,color:#000
    style F3 fill:#fff3cd,stroke:#856404,color:#000
    style F4 fill:#fff3cd,stroke:#856404,color:#000
```

**Lệnh chẩn đoán**:
```bash
kubectl get endpoints my-service
# NAME         ENDPOINTS                      AGE
# my-service   10.244.0.5:8080,10.244.0.6:8080   5m    ← OK
# my-service   <none>                         5m    ← PROBLEM: không có endpoint
```

Nếu `<none>`:
- Selector Service không khớp bất kỳ Pod nào. `kubectl get svc my-service -o yaml | grep -A3 selector` xem selector. `kubectl get pods --show-labels` xem labels.
- Pod có đủ label nhưng `0/1 Ready` → Service loại ra. Fix readiness.

### Pattern B — "Pod OOMKilled"

```bash
kubectl describe pod my-pod | grep -A5 "Last State"
# Last State:     Terminated
#   Reason:       OOMKilled
#   Exit Code:    137               ← 128 + 9 (SIGKILL)
```

**Fix**:
```yaml
resources:
  requests:
    memory: 256Mi
  limits:
    memory: 512Mi        # ← tăng lên, VÀ fix memory leak nếu có
```

Note: chỉ tăng limit **không fix gốc** nếu app leak memory — sau 1-2 giờ sẽ lại OOM. Dùng profiler (jmap, pprof, heap snapshot) để tìm leak.

### Pattern C — "DNS resolution fails"

```bash
kubectl exec my-pod -- nslookup backend
# ;; connection timed out; no servers could be reached
```

**Chẩn đoán**:
```bash
# 1) CoreDNS Pod có healthy không?
kubectl get pods -n kube-system -l k8s-app=kube-dns
# coredns-xxx   1/1   Running   0   10d    ← OK

# 2) /etc/resolv.conf trong Pod?
kubectl exec my-pod -- cat /etc/resolv.conf
# nameserver 10.96.0.10            ← phải trỏ tới Service CoreDNS
# search default.svc.cluster.local svc.cluster.local cluster.local

# 3) Service CoreDNS có endpoints?
kubectl get endpoints -n kube-system kube-dns
# kube-dns   10.244.0.2:53,10.244.0.3:53   10d
```

Nếu CoreDNS down → cả cluster không resolve DNS được. Restart: `kubectl rollout restart deployment/coredns -n kube-system`.

## 🧭 Decision tree — "App không hoạt động, bắt đầu từ đâu?"

```mermaid
flowchart TD
    A[App không hoạt động] --> B[kubectl get pods]
    B --> Q1{STATUS?}

    Q1 -->|Pending| P[describe → Events<br/>FailedScheduling?<br/>→ resource/affinity/PVC]
    Q1 -->|ContainerCreating stuck| CC[describe → Events<br/>FailedMount? Secret/ConfigMap/PVC?]
    Q1 -->|ImagePullBackOff| IP[describe → Events<br/>Image name sai? auth? network?]
    Q1 -->|CrashLoopBackOff| CL[logs --previous<br/>describe → Last State<br/>OOMKilled? Exit code?]
    Q1 -->|Running 0/1 Ready| R0[describe → Conditions<br/>Events: Readiness probe failed?<br/>→ exec + curl probe URL]
    Q1 -->|Running 1/1 nhưng user vẫn lỗi| R1[kubectl get endpoints svc<br/>→ check selector, NetworkPolicy, Ingress]

    P --> FIX[Fix → verify: kubectl get pods]
    CC --> FIX
    IP --> FIX
    CL --> FIX
    R0 --> FIX
    R1 --> FIX

    style A fill:#f8d7da,stroke:#721c24,color:#000
    style B fill:#d1ecf1,stroke:#0c5460,color:#000
    style FIX fill:#d4edda,stroke:#155724,color:#000
    style P fill:#fff3cd,stroke:#856404,color:#000
    style CC fill:#fff3cd,stroke:#856404,color:#000
    style IP fill:#fff3cd,stroke:#856404,color:#000
    style CL fill:#fff3cd,stroke:#856404,color:#000
    style R0 fill:#fff3cd,stroke:#856404,color:#000
    style R1 fill:#fff3cd,stroke:#856404,color:#000
```

In sơ đồ này, dán cạnh màn hình. Khi hoảng, mắt tìm nhánh → đỡ panic.

## 🧪 Lab chaos — "Cascading failure lúc 3h sáng"

Bối cảnh: bạn là SRE on-call. Alert "frontend trả 500 toàn bộ request". Stack: `frontend` → `api` → `db`. Deploy mới cách đây 10 phút. Có 3 vấn đề **chồng lên nhau** — bạn phải debug từng lớp.

### Setup

```bash
kubectl create namespace lab09
kubectl config set-context --current --namespace=lab09
```

Tạo file `stack.yaml` **cố ý có 3 bug**:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: api-config
data:
  # Bug 1: thiếu key DB_HOST (frontend đọc từ ConfigMap khi start)
  LOG_LEVEL: "info"
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
spec:
  replicas: 2
  selector:
    matchLabels: {app: api}
  template:
    metadata:
      labels: {app: api}
    spec:
      containers:
      - name: api
        image: hashicorp/http-echo:0.2.3
        args:
        - "-text={\"status\":\"ok\"}"
        - "-listen=:5678"
        ports:
        - containerPort: 5678
        readinessProbe:
          httpGet:
            path: /healthz              # Bug 2: http-echo không có /healthz, nó chỉ trả text ở /
            port: 5678
          initialDelaySeconds: 2
          periodSeconds: 3
---
apiVersion: v1
kind: Service
metadata:
  name: api
spec:
  selector:
    app: api
  ports:
  - port: 80
    targetPort: 5678
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend
spec:
  replicas: 1
  selector:
    matchLabels: {app: frontend}
  template:
    metadata:
      labels: {app: frontend}
    spec:
      containers:
      - name: frontend
        image: nicolaka/netshoot
        command: ["sh","-c"]
        args:
        - |
          # Bug 3: env DB_URL thiếu — app sẽ crash khi start
          if [ -z "$DB_URL" ]; then
            echo "FATAL: DB_URL env missing"
            exit 1
          fi
          while true; do
            echo "Calling api..."
            curl -sf http://api/healthz || echo "api call failed"
            sleep 5
          done
        envFrom:
        - configMapRef:
            name: api-config          # ConfigMap không có DB_URL
```

Apply:
```bash
kubectl apply -f stack.yaml
```

### Act 1 — "Nhìn toàn cảnh, không đoán"

```bash
kubectl get pods
# NAME                       READY   STATUS             RESTARTS   AGE
# api-xxxxx-yyy              0/1     Running            0          1m
# api-xxxxx-zzz              0/1     Running            0          1m
# frontend-aaaaa-bbb         0/1     CrashLoopBackOff   3          1m
```

Mở Notes, ghi timeline:

| Time | Observation | Hypothesis |
| --- | --- | --- |
| 03:00 | `get pods`: api 0/1 Running, frontend CrashLoopBackOff | 2 vấn đề cùng lúc. Fix từng cái, không gộp. |

> [!IMPORTANT]
> **Đừng fix cả 2 cùng lúc**. Fix 1 → verify → fix cái tiếp. Không thì không biết cái nào do bạn fix.

### Act 2 — "Frontend chết trước, fix frontend"

```bash
kubectl logs frontend-aaaaa-bbb --previous
# FATAL: DB_URL env missing
```

Clear! Frontend expect env `DB_URL`. ConfigMap `api-config` không có. 2 cách fix:

- Sửa ConfigMap: thêm `DB_URL: "postgres://..."`.
- Sửa Deployment: thêm env riêng.

Chọn sửa ConfigMap (gần nhất với ý định code):

```bash
kubectl edit configmap api-config
# Thêm dòng:
#   DB_URL: "postgres://db.lab09.svc:5432/app"
```

Hoặc dùng `kubectl patch`:
```bash
kubectl patch configmap api-config --type merge -p '{"data":{"DB_URL":"postgres://db.lab09.svc:5432/app"}}'
```

Restart frontend để pick up config mới (ConfigMap mount env **không auto-reload**):
```bash
kubectl rollout restart deployment/frontend
```

Verify:
```bash
kubectl get pods -w          # watch
# frontend-ccccc-ddd   1/1   Running   0   10s     ← OK
```

Timeline:
| 03:02 | logs --previous: "DB_URL env missing" | fix ConfigMap, rollout restart |
| 03:03 | frontend 1/1 Running | Act 2 fixed |

### Act 3 — "API vẫn 0/1, giờ tới nó"

```bash
kubectl get pods
# api-xxxxx-yyy     0/1   Running   0   5m    ← vẫn 0/1
# frontend-...      1/1   Running   0   2m
```

Describe api:
```bash
kubectl describe pod api-xxxxx-yyy
# ...
# Events:
#   Warning  Unhealthy  10s (x50 over 5m)  kubelet  Readiness probe failed: HTTP probe failed with statuscode: 404
```

Readiness probe 404. Hypothesis: URL probe sai. Vào Pod kiểm:

```bash
kubectl exec api-xxxxx-yyy -- wget -qO- http://localhost:5678/
# {"status":"ok"}

kubectl exec api-xxxxx-yyy -- wget -qO- http://localhost:5678/healthz
# wget: server returned error: HTTP/1.1 404 Not Found
```

`http-echo` chỉ serve `/`, không có `/healthz`. Probe URL sai. Fix:

```bash
kubectl edit deployment api
# Sửa:
#   readinessProbe:
#     httpGet:
#       path: /              ← từ /healthz
```

Verify:
```bash
kubectl get pods -w
# api-xxxxx-yyy1   1/1   Running   0   5s    ← OK
# api-xxxxx-yyy2   1/1   Running   0   5s
```

Timeline:
| 03:05 | describe: "Readiness probe failed 404" | URL /healthz sai |
| 03:05 | exec wget: / trả OK, /healthz 404 | confirm, fix path probe |
| 03:06 | api 1/1 Running | Act 3 fixed |

### Act 4 — "Frontend vẫn fail call api, sao?"

```bash
kubectl logs frontend-ccccc-ddd --tail=20
# Calling api...
# api call failed
# Calling api...
# api call failed
```

Frontend gọi `http://api/healthz` fail. Nhưng api đã 1/1. Vào frontend test:

```bash
kubectl exec -it frontend-ccccc-ddd -- sh
~ # curl -v http://api/healthz
# * Connected to api (10.96.x.x) port 80
# > GET /healthz HTTP/1.1
# < HTTP/1.1 404 Not Found
```

Service resolve OK, connect OK, nhưng **frontend vẫn gọi `/healthz`** — app frontend hardcode path này.

2 cách fix:
- Sửa frontend gọi `/` (code change).
- Để đơn giản lab: sửa args frontend trong Deployment (giả vờ là code fix).

```bash
kubectl edit deployment frontend
# Sửa dòng curl: curl -sf http://api/  (bỏ /healthz)
```

Verify:
```bash
kubectl logs -f frontend-$(kubectl get pod -l app=frontend -o jsonpath='{.items[0].metadata.name}')
# Calling api...
# (không còn "api call failed")
```

Timeline:
| 03:08 | logs frontend: "api call failed" lặp | call URL sai |
| 03:08 | exec curl: /healthz 404 | frontend hardcode path cũ |
| 03:09 | Fix args → logs clean | Act 4 fixed |

### Act 5 — "Giờ cố ý OOM để thấy OOMKilled"

Patch api với memory limit siêu thấp:
```bash
kubectl set resources deployment/api --limits=memory=4Mi
# deployment.apps/api resource requirements updated
```

Watch:
```bash
kubectl get pods -w
# api-xxxxx   0/1   OOMKilled   0   2s
# api-xxxxx   0/1   CrashLoopBackOff   1   5s
```

Describe:
```bash
kubectl describe pod api-xxxxx | grep -A8 "Last State"
# Last State:     Terminated
#   Reason:       OOMKilled
#   Exit Code:    137
```

Fix (tăng lên hợp lý):
```bash
kubectl set resources deployment/api --limits=memory=64Mi
```

Verify Pod lại Running. Bài học: `OOMKilled + Exit 137` là dấu hiệu quen thuộc — luôn check `Last State` qua `describe`.

### Act 6 — "Dùng kubectl debug cho distroless"

Thử ephemeral container (nếu Pod đang distroless):
```bash
kubectl debug api-xxxxx -it --image=nicolaka/netshoot --target=api
# netshoot ~ # curl localhost:5678
# {"status":"ok"}
# netshoot ~ # exit
```

Ephemeral container cho phép dùng `curl`, `dig`... dù container app không có. Verify không mất Pod:
```bash
kubectl get pod api-xxxxx
# api-xxxxx   1/1   Running   0   10m    ← vẫn OK, chỉ thêm ephemeral container
```

### Act 7 — Dọn dẹp

```bash
kubectl delete namespace lab09
# namespace "lab09" deleted
kubectl config set-context --current --namespace=default
```

### Tóm tắt lab

| Act | Việc | Bài học |
| :---: | --- | --- |
| 1 | `get pods` tổng quan, không fix ngay | Nhìn trước khi chạm |
| 2 | `logs --previous` tìm "DB_URL missing" | CrashLoop → luôn dùng `--previous` |
| 3 | `describe` + `exec wget` tìm probe path sai | 404 probe = URL sai, exec để verify |
| 4 | App vẫn fail sau khi infra ok → vào app log | Infra OK ≠ app OK |
| 5 | OOMKilled: describe Last State | Exit 137 = OOM, nhớ Last State |
| 6 | `kubectl debug` ephemeral | Debug distroless không cần delete Pod |
| 7 | Delete namespace sạch | Lab dọn gọn |

## ✅ Check — sẵn sàng cho Module 10?

- [ ] Giải thích được **5 trạng thái Pod cần debug** và lệnh chẩn đoán đầu tiên cho mỗi trạng thái.
- [ ] Phân biệt `logs` vs `logs --previous` và biết khi nào dùng `--previous`.
- [ ] Đọc được `describe pod` và chỉ ra Events, Conditions, Last State ở đâu.
- [ ] Dùng được `kubectl debug` để tạo ephemeral container.
- [ ] Giải thích "Running 1/1" khác "Service có endpoints" khác "user thấy OK" — 3 tầng khác nhau.
- [ ] Có thói quen **ghi timeline** khi debug, tách quan sát khỏi suy luận (bài học từ docker-lab module 08).

## 📚 Đọc thêm

- [Kubernetes.io — Debug Running Pods](https://kubernetes.io/docs/tasks/debug/debug-application/debug-running-pod/)
- [Kubernetes.io — Ephemeral Containers](https://kubernetes.io/docs/concepts/workloads/pods/ephemeral-containers/)
- [nicolaka/netshoot](https://github.com/nicolaka/netshoot) — image debug chuẩn industry
- Blog: *"Life of a Packet in Kubernetes"* — khi network kỳ lạ, bài này giúp hiểu luồng.

---

**Tiếp theo:** [Module 10 — Helm](10-helm.vi.md)
