# 12. HPA & Job/CronJob — Auto-scale và batch workload

**Mục tiêu:** Sau module này, bạn **biết khi nào cần autoscale và khi nào không**, viết được HPA cho Deployment, chạy được Job 1 lần cho batch task, chạy được CronJob theo schedule, và **tránh 4 pitfall CronJob** đã từng hạ cluster người khác (missed runs, concurrent runs, TZ confusion, old jobs tích tụ). Đây là module cuối Phase 2 — **sau module này bạn hoàn thành k8s-lab**.

## 🤔 Các từ cần biết trước

| Từ | Nghĩa (plain language) |
| --- | --- |
| **HPA** (HorizontalPodAutoscaler) | Tự tăng/giảm **số replica** theo metric (CPU, mem, custom). |
| **VPA** (VerticalPodAutoscaler) | Tự tăng/giảm **resource request** của Pod. Ít dùng hơn HPA. |
| **Cluster Autoscaler** | Tự thêm/bớt **node** trong cluster khi Pod không đủ chỗ. |
| **metrics-server** | Component nhỏ chạy trong cluster, thu thập CPU/mem từ kubelet → HPA đọc. |
| **Cool-down** | Thời gian HPA chờ sau khi scale để tránh "flapping" (lên xuống liên tục). |
| **Job** | Chạy Pod đến **hoàn thành** (exit 0). Dùng cho batch: backup, migration, 1-shot task. |
| **CronJob** | Job chạy theo lịch (cron syntax). |
| **completions** | Số Pod cần hoàn thành thành công để Job coi là xong. |
| **parallelism** | Số Pod chạy **song song** cùng lúc. |
| **backoffLimit** | Số lần retry Pod fail trước khi Job đánh dấu Failed. |
| **concurrencyPolicy** | CronJob: cho phép run mới khi run cũ chưa xong? `Allow` / `Forbid` / `Replace`. |
| **hey** | Tool đơn giản tạo HTTP load (dùng để test HPA). |

## 🍽 Analogy cốt lõi

> [!IMPORTANT]
> **HPA = nhà hàng thuê thêm bồi bàn khi khách đông, sa thải khi vắng**.
>
> Chủ nhà hàng đặt rule: "Mỗi bồi phục vụ tối đa 10 bàn. Khi quá tải (>70% bàn phục vụ) → thuê thêm. Khi rảnh (< 30%) → sa thải, nhưng chờ 5 phút trước khi sa thải để tránh thuê-sa-thải liên tục khi khách lên xuống."
>
> Có giới hạn: **min 3 bồi** (luôn giữ dù đêm vắng), **max 20 bồi** (trần, không thuê thêm nữa dù quá tải — tránh bùng chi phí).
>
> **Job = thuê người làm việc có kết thúc**. "Dọn kho 1 lần, xong về". Khác nhân viên full-time (Deployment).
>
> **CronJob = lịch dọn kho định kỳ**. "Thứ Bảy 2h sáng mỗi tuần, dọn kho 1 lần".

## 🎬 Scenario — Flash sale Black Friday

**WHO**: Supermomos. 1 backend Deployment, 3 replica cố định.
**WHAT**: Black Friday 6h sáng. Traffic 1,000 req/phút → 25,000 req/phút trong 10 phút.
**WHEN**: Kéo dài 2 tiếng, sau đó giảm dần về bình thường cuối ngày.

**Không có HPA**: Bạn SSH, `kubectl scale deployment backend --replicas=20`. Traffic giảm lúc 10h sáng → bạn đang họp, quên scale xuống → trả 20 Pod cả ngày = tốn $200 cloud bill không cần. Hoặc tệ hơn: bạn ngủ, không ai scale lên → request timeout → mất doanh thu.

**Có HPA** (min=3, max=25, target CPU=70%):
- 6h sáng traffic tăng → CPU vượt 70% → HPA thấy → scale 3 → 7 → 15 → 20 (dần dần, mỗi 15s review).
- 10h traffic giảm → CPU dropo → HPA chờ cool-down 5 phút → scale xuống dần 20 → 10 → 5 → 3.
- Bạn ngủ ngon. Chi phí đúng nhu cầu.

Đó là HPA.

**Scenario thứ 2** — hằng đêm 2h, bạn muốn dump DB snapshot ra S3:
- Không có K8s: SSH server, chạy script, hy vọng server không crash giữa chừng.
- CronJob: định nghĩa 1 lần, K8s tự chạy, retry nếu fail, log mỗi lần chạy, giữ lịch sử.

Đó là CronJob.

## 📊 Phần 1 — HPA (HorizontalPodAutoscaler)

### Kiến trúc

```mermaid
flowchart LR
    MS[metrics-server<br/>thu CPU/mem từ kubelet] -->|API metrics.k8s.io| HPA[HPA controller<br/>mỗi 15s review]
    HPA -->|so với target| D{currentMetric vs targetMetric}
    D -->|cao hơn| UP[Scale UP replica]
    D -->|thấp hơn + sau cool-down| DOWN[Scale DOWN replica]
    D -->|trong range| NOOP[Giữ nguyên]
    UP --> DEP[Deployment]
    DOWN --> DEP
    DEP --> POD[Pods]
    POD --> KUBE[kubelet] --> MS

    style MS fill:#d1ecf1,stroke:#0c5460,color:#000
    style HPA fill:#fff3cd,stroke:#856404,color:#000
    style D fill:#fff3cd,stroke:#856404,color:#000
    style UP fill:#d4edda,stroke:#155724,color:#000
    style DOWN fill:#d4edda,stroke:#155724,color:#000
    style NOOP fill:#e2e3e5,stroke:#383d41,color:#000
```

HPA controller chạy trong control plane. Mỗi 15s:
1. Đọc current metric (CPU %, mem %) từ metrics-server.
2. Tính `desiredReplicas = ceil(currentReplicas × currentMetric / targetMetric)`.
3. Clamp trong `[minReplicas, maxReplicas]`.
4. So với current, nếu khác → scale Deployment.

Công thức ví dụ: 3 replica, CPU average 90%, target 70% → `desired = ceil(3 × 90/70) = ceil(3.86) = 4`. Scale lên 4.

### Cài metrics-server

OrbStack K8s không có sẵn metrics-server. Cài:

```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml

# metrics-server mặc định yêu cầu TLS verify giữa nó với kubelet.
# Trên cluster dev (self-signed cert), phải thêm --kubelet-insecure-tls:
kubectl -n kube-system patch deployment metrics-server --type=json \
  -p='[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}]'

# Chờ 1-2 phút, verify
kubectl top nodes
# NAME       CPU(cores)   CPU%   MEMORY(bytes)   MEMORY%
# orbstack   150m         7%     800Mi           10%
kubectl top pods -A
```

> [!NOTE]
> Managed cluster (EKS, GKE, AKS) thường có metrics-server sẵn hoặc add-on 1 click. OrbStack không — cài tay như trên.

### HPA YAML

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: backend-hpa
spec:
  scaleTargetRef:                       # scale cái gì
    apiVersion: apps/v1
    kind: Deployment
    name: backend                       # tên Deployment
  minReplicas: 2                        # đáy, luôn giữ ít nhất 2 Pod
  maxReplicas: 20                       # trần, không scale quá 20
  metrics:
  - type: Resource
    resource:
      name: cpu                         # dựa trên CPU
      target:
        type: Utilization
        averageUtilization: 70          # giữ CPU trung bình ~70% requests
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80          # hoặc memory ~80%
  behavior:                             # fine-tune scale behavior (optional)
    scaleDown:
      stabilizationWindowSeconds: 300   # chờ 5 phút sau khi metric giảm mới scale down
      policies:
      - type: Percent
        value: 50                       # scale down tối đa 50% replica/lần
        periodSeconds: 60
    scaleUp:
      stabilizationWindowSeconds: 0     # scale up ngay, không chờ
      policies:
      - type: Percent
        value: 100                      # có thể double replica mỗi phút
        periodSeconds: 60
      - type: Pods
        value: 4                        # hoặc thêm 4 Pod mỗi phút
        periodSeconds: 60
      selectPolicy: Max                 # dùng policy cho scale nhanh hơn
```

Field quan trọng:
- `scaleTargetRef`: Deployment/StatefulSet target.
- `minReplicas` / `maxReplicas`: đáy và trần. **Luôn set cả 2**.
- `metrics`: list điều kiện. Nhiều metric → HPA chọn **giá trị cao nhất** (an toàn — scale theo metric bùng nhất).
- `target.type: Utilization` → % của `requests`. **Pod bắt buộc có `resources.requests`** để tính %.
- `target.type: AverageValue` → giá trị absolute (e.g. 500m CPU/Pod).
- `behavior` (v2): fine-tune cool-down, bước scale. Mặc định cũng dùng được.

### Pod cần `requests`

```yaml
# Trong Deployment template
containers:
- name: app
  resources:
    requests:
      cpu: 100m           # bắt buộc cho HPA CPU %
      memory: 128Mi       # bắt buộc cho HPA memory %
    limits:
      cpu: 500m
      memory: 512Mi
```

**Không có `requests`** → HPA không tính được % → hiển thị `<unknown>` → không scale.

> [!IMPORTANT]
> **Nguyên tắc vàng của HPA**: `request` phải phản ánh **tải trung bình** của Pod, không phải peak. Nếu set request quá cao (ví dụ 500m) để "phòng hờ", HPA sẽ chỉ scale khi CPU vượt 70% của 500m = 350m — nghĩa là Pod đã dùng ~70% core thật mới scale. Set request quá thấp → scale quá nhạy (flapping). Baseline: 1-2 tuần quan sát `kubectl top pod`, lấy p50 làm request.

### Quan sát HPA

```bash
kubectl get hpa
# NAME          REFERENCE            TARGETS                MINPODS  MAXPODS  REPLICAS  AGE
# backend-hpa   Deployment/backend   15%/70%, 20%/80%       2        20       3         10m
# TARGETS = current / target cho mỗi metric

kubectl describe hpa backend-hpa
# ...
# Conditions:
#   Type            Status  Reason            Message
#   AbleToScale     True    ReadyForNewScale
#   ScalingActive   True    ValidMetricFound
#   ScalingLimited  False   DesiredWithinRange
# Events:
#   New size: 5; reason: cpu resource utilization (percentage of request) above target
```

Đọc:
- `TARGETS 15%/70%`: hiện CPU trung bình 15% (target 70%) → thấp → không scale up. Nếu giảm lâu → scale down.
- `ScalingActive True` = HPA đang hoạt động. Nếu `False` → thường do metrics-server lỗi hoặc không có `requests`.
- Events chỉ rõ lần scale gần nhất, lý do.

### Pitfall HPA phổ biến

| Pitfall | Triệu chứng | Fix |
| --- | --- | --- |
| Không có `requests` | HPA TARGETS = `<unknown>`, không scale | Set `resources.requests` cho Pod |
| metrics-server chưa cài | HPA `FailedGetResourceMetric` | `kubectl apply` metrics-server |
| CPU nhìn tổng, không trung bình | HPA scale quá chậm | HPA đã dùng average mặc định — ok |
| Flapping (lên xuống liên tục) | Pod scale lên scale xuống lặp | Tăng `stabilizationWindowSeconds` cho scaleDown (5-10 phút) |
| maxReplicas quá cao | Cluster hết resource | Set max hợp lý với cluster capacity |
| App start chậm (Java 60s) | HPA scale lên nhưng Pod chưa ready → không đỡ tải | Fix startup time, hoặc tăng `minReplicas` |

### VPA và Cluster Autoscaler — brief

**VPA** (VerticalPodAutoscaler): thay vì tăng số Pod, **tăng CPU/mem của mỗi Pod**. Ít dùng hơn vì:
- Thay đổi resource request → Pod **restart**. Không zero-downtime như HPA.
- Khó pair với HPA (xung đột).

**Cluster Autoscaler**: khi Pod Pending do không node nào đủ chỗ → thêm node (managed cloud). Cũng scale down node khi idle. Cài trong managed K8s (EKS, GKE) — không phải HPA.

> [!TIP]
> **Thứ tự scale**:
> 1. HPA → thêm Pod trong cluster hiện tại
> 2. Pod Pending (no room) → Cluster Autoscaler thêm node
> 3. Nếu không có Cluster Autoscaler: HPA scale lên nhưng Pod Pending → không giải quyết. Cần preprovision cluster đủ to.

## ⏰ Phần 2 — Job & CronJob

### Job — chạy Pod đến hoàn thành

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: db-migration
spec:
  completions: 1                        # cần 1 Pod complete (exit 0) là xong
  parallelism: 1                        # chạy 1 Pod cùng lúc
  backoffLimit: 3                       # Pod fail → retry 3 lần rồi đánh dấu Failed
  activeDeadlineSeconds: 600            # giới hạn 10 phút toàn Job (timeout)
  ttlSecondsAfterFinished: 3600         # auto-delete Job sau 1h hoàn thành (dọn rác)
  template:
    spec:
      restartPolicy: OnFailure          # restart container nếu fail (khác với Deployment: Always)
      containers:
      - name: migrate
        image: my-backend:v2
        command: ["python", "manage.py", "migrate"]
        env:
        - name: DB_HOST
          value: postgres
```

Các mode Job (qua combination `completions` + `parallelism`):
- **1 task**: `completions: 1, parallelism: 1` — chạy 1 Pod, xong.
- **Fixed count**: `completions: 10, parallelism: 3` — cần 10 Pod xong, mỗi lúc 3 chạy song song.
- **Work queue** (không set `completions`): `parallelism: 5` — 5 Pod chạy, mỗi Pod self-terminate khi queue cạn.

### Verify Job

```bash
kubectl apply -f job.yaml

kubectl get jobs
# NAME            STATUS     COMPLETIONS   DURATION   AGE
# db-migration    Running    0/1           10s        10s
# db-migration    Complete   1/1           25s        30s

kubectl get pods -l job-name=db-migration
# NAME                   READY   STATUS      RESTARTS   AGE
# db-migration-abc12     0/1     Completed   0          30s

kubectl logs job/db-migration
# (hoặc kubectl logs <pod-name>)
# Running migrations...
# Applied: 0001_initial
# Done.

# Xoá
kubectl delete job db-migration
# → cũng xoá Pod của Job
```

### Khi nào dùng Job

Dùng cho **task có kết thúc**:
- Database migration
- Backup data
- Report generation
- Data import/export
- Compile asset

**Không dùng Job** cho:
- Long-running service (dùng Deployment)
- Scheduled task định kỳ (dùng CronJob)

### CronJob — Job theo lịch

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: db-backup
spec:
  schedule: "0 2 * * *"                 # cron syntax: 2h sáng mỗi ngày
  timeZone: "Asia/Ho_Chi_Minh"          # TZ (K8s 1.27+). Mặc định UTC.
  concurrencyPolicy: Forbid             # nếu job cũ chưa xong, SKIP run mới
  successfulJobsHistoryLimit: 3         # giữ lịch sử 3 job thành công
  failedJobsHistoryLimit: 1             # giữ 1 job fail (để debug)
  startingDeadlineSeconds: 300          # nếu miss run (cluster down) → start trong 5 phút sau là OK
  jobTemplate:
    spec:
      backoffLimit: 2
      ttlSecondsAfterFinished: 86400    # auto-delete job sau 1 ngày
      template:
        spec:
          restartPolicy: OnFailure
          containers:
          - name: backup
            image: my-backup:v1
            command: ["sh", "-c", "pg_dump $DB_URL | gzip > /backup/$(date +%F).sql.gz && aws s3 cp ..."]
            env:
            - name: DB_URL
              valueFrom:
                secretKeyRef:
                  name: db-secret
                  key: url
```

### Cron syntax

```
┌───── minute (0-59)
│ ┌─── hour (0-23)
│ │ ┌─ day of month (1-31)
│ │ │ ┌─ month (1-12)
│ │ │ │ ┌─ day of week (0-6, 0=Sun)
│ │ │ │ │
* * * * *
```

Mẫu:
- `*/5 * * * *` — mỗi 5 phút
- `0 * * * *` — mỗi giờ (phút 0)
- `0 2 * * *` — 2h sáng mỗi ngày
- `0 2 * * 0` — 2h sáng mỗi Chủ nhật
- `0 9-17 * * 1-5` — mỗi giờ 9h-17h, thứ Hai-Sáu
- `0 0 1 * *` — 0h ngày 1 mỗi tháng

Test trước: dùng [crontab.guru](https://crontab.guru/) paste expression → thấy mô tả tiếng Anh + next run.

### concurrencyPolicy

| Policy | Hành vi |
| --- | --- |
| `Allow` (default) | Chạy song song. Job trước chưa xong, job mới vẫn start. |
| `Forbid` | Skip run mới nếu job trước đang chạy. Dùng cho backup, migration (không nên chồng). |
| `Replace` | Xoá job cũ đang chạy, start job mới. Dùng cho task có state mới ghi đè cũ. |

> [!CAUTION]
> Mặc định `Allow` nguy hiểm cho job dài. Ví dụ: backup mỗi giờ nhưng chạy 90 phút. Sau 1 ngày có 24 job cùng chạy → DB quá tải, cluster hết Pod slot. **Luôn cân nhắc `Forbid`** cho backup / migration.

### 4 pitfall CronJob

#### Pitfall 1 — Missed runs khi cluster down

Nếu cluster down lúc schedule đến hạn, CronJob **không "catch up"** mặc định. Phải set `startingDeadlineSeconds`:

```yaml
startingDeadlineSeconds: 300    # nếu chưa start được trong 5 phút sau schedule → skip run này, chờ lần sau
```

Không set → nếu miss > 100 runs → CronJob bị disable vĩnh viễn (feature chống thrash). Phải tay re-apply.

#### Pitfall 2 — Concurrent runs

Đã nói ở trên. `concurrencyPolicy: Forbid` cho job trọng yếu.

#### Pitfall 3 — TZ confusion

K8s mặc định dùng **UTC**. `schedule: "0 9 * * *"` = 9h sáng **UTC** = 16h chiều VN. Nhầm giờ = backup chạy sai thời điểm.

```yaml
timeZone: "Asia/Ho_Chi_Minh"    # K8s 1.27+ hỗ trợ
```

Nếu K8s < 1.27 (không support `timeZone`): tính cron theo UTC. "9h sáng VN" = "2:00 UTC" = `0 2 * * *`.

#### Pitfall 4 — Old jobs tích tụ

Mặc định CronJob giữ 3 success + 1 failed job. Sau 100 runs, có 100 Pod completed nằm trong cluster → `etcd` nặng, `kubectl get pods` chậm.

```yaml
successfulJobsHistoryLimit: 3    # chỉ giữ 3 success gần nhất
failedJobsHistoryLimit: 1
# Hoặc:
ttlSecondsAfterFinished: 86400   # trong jobTemplate, auto-delete job sau 1 ngày
```

### Quan sát CronJob

```bash
kubectl get cronjobs
# NAME         SCHEDULE      SUSPEND   ACTIVE   LAST SCHEDULE   AGE
# db-backup    0 2 * * *     False     0        10h             1d

kubectl get jobs -l cronjob=db-backup
# NAME                      STATUS     COMPLETIONS   DURATION   AGE
# db-backup-28395960        Complete   1/1           45s        10h
# db-backup-28396020        Complete   1/1           42s        11h

# Trigger manual (không chờ schedule, dùng cho test)
kubectl create job --from=cronjob/db-backup manual-backup-$(date +%s)
```

## 🧪 Lab chaos — HPA scale + CronJob chồng + TZ sai

### Setup

```bash
kubectl create namespace lab12
kubectl config set-context --current --namespace=lab12
```

Cài metrics-server (nếu chưa):
```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
kubectl -n kube-system patch deployment metrics-server --type=json \
  -p='[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}]'

# Chờ 1 phút
kubectl top nodes
```

### Act 1 — Deploy podinfo + HPA

```yaml
# podinfo.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: podinfo
spec:
  replicas: 2
  selector:
    matchLabels: {app: podinfo}
  template:
    metadata:
      labels: {app: podinfo}
    spec:
      containers:
      - name: podinfo
        image: stefanprodan/podinfo:6.5.3
        ports:
        - containerPort: 9898
        resources:
          requests:
            cpu: 50m                        # bắt buộc cho HPA CPU %
            memory: 64Mi
          limits:
            cpu: 200m
            memory: 128Mi
---
apiVersion: v1
kind: Service
metadata:
  name: podinfo
spec:
  selector: {app: podinfo}
  ports:
  - port: 9898
    targetPort: 9898
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: podinfo-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: podinfo
  minReplicas: 2
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 50               # scale khi CPU > 50% của requests (50m)
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 60         # ngắn cho lab (prod 300s)
```

```bash
kubectl apply -f podinfo.yaml

# Chờ HPA báo metrics
kubectl get hpa -w
# NAME          REFERENCE            TARGETS     MINPODS  MAXPODS  REPLICAS
# podinfo-hpa   Deployment/podinfo   0%/50%      2        10       2
```

Nếu TARGETS là `<unknown>` 1 phút sau → chờ metrics-server collect xong.

### Act 2 — Generate load, watch scale up

Terminal 1 — watch HPA + Pods:
```bash
watch -n 2 'kubectl get hpa; echo; kubectl get pods -l app=podinfo'
```

Terminal 2 — tạo load (dùng ad-hoc Pod):
```bash
kubectl run loadgen --rm -it --image=busybox -- sh
# / # while true; do wget -q -O- http://podinfo.lab12.svc:9898/ > /dev/null; done
```

Trong Terminal 1, sau 30-60s thấy:
```
podinfo-hpa   Deployment/podinfo   80%/50%   2  10  2    ← CPU vượt target
podinfo-hpa   Deployment/podinfo   120%/50%  2  10  4    ← HPA scale lên 4
podinfo-hpa   Deployment/podinfo   65%/50%   2  10  6    ← scale tiếp
podinfo-hpa   Deployment/podinfo   48%/50%   2  10  8
```

Dừng load: trong Terminal 2 `Ctrl+C`, `exit`. Watch tiếp:
```
podinfo-hpa   Deployment/podinfo   2%/50%    2  10  8     ← CPU drop
# Chờ stabilization window 60s
podinfo-hpa   Deployment/podinfo   2%/50%    2  10  6
podinfo-hpa   Deployment/podinfo   2%/50%    2  10  4
podinfo-hpa   Deployment/podinfo   2%/50%    2  10  2     ← về min
```

Scale down chậm hơn scale up (theo thiết kế — tránh flapping).

### Act 3 — Job fail, backoffLimit kick in

```yaml
# bad-job.yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: flaky-job
spec:
  backoffLimit: 3                            # retry 3 lần
  template:
    spec:
      restartPolicy: OnFailure
      containers:
      - name: flaky
        image: busybox
        command: ["sh","-c"]
        args:
        - |
          # Random fail: 50% chance exit 1
          if [ $((RANDOM % 2)) -eq 0 ]; then
            echo "FAIL: random exit 1"
            exit 1
          fi
          echo "SUCCESS"
```

```bash
kubectl apply -f bad-job.yaml

kubectl get jobs -w
# NAME         STATUS     COMPLETIONS   DURATION   AGE
# flaky-job    Running    0/1           5s         5s
# flaky-job    Failed     0/1           30s        30s       ← fail sau 3 retry
# (Hoặc Complete nếu may mắn)

kubectl get pods -l job-name=flaky-job
# NAME               STATUS     RESTARTS
# flaky-job-abc12    Error      0
# flaky-job-def34    Error      0
# flaky-job-ghi56    Error      0
# flaky-job-jkl78    Error      0         ← 3 retry + 1 attempt gốc = 4 Pod

kubectl logs flaky-job-abc12
# FAIL: random exit 1
```

Fix — tăng `backoffLimit` hoặc fix job code:
```bash
kubectl delete job flaky-job
```

### Act 4 — CronJob mỗi phút, mỗi lần 90s → concurrent

```yaml
# long-cronjob.yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: slow-task
spec:
  schedule: "* * * * *"                      # mỗi phút
  concurrencyPolicy: Allow                   # DEFAULT, nguy hiểm
  jobTemplate:
    spec:
      template:
        spec:
          restartPolicy: OnFailure
          containers:
          - name: slow
            image: busybox
            command: ["sh","-c","echo 'starting'; sleep 90; echo 'done'"]
```

```bash
kubectl apply -f long-cronjob.yaml

# Chờ 3-5 phút, quan sát
kubectl get jobs
# NAME                    STATUS     COMPLETIONS   DURATION   AGE
# slow-task-28400000      Running    0/1           2m         2m
# slow-task-28400060      Running    0/1           1m         1m
# slow-task-28400120      Running    0/1           30s        30s          ← 3 job cùng chạy!
```

Mỗi job 90s nhưng schedule mỗi 60s → các job chồng lên nhau. Fix:

```bash
kubectl patch cronjob slow-task -p '{"spec":{"concurrencyPolicy":"Forbid"}}'

# Chờ các job cũ xong, quan sát
kubectl get jobs
# → chỉ 1 job chạy tại 1 thời điểm. Nếu job trước chưa xong lúc schedule tới, run mới SKIP.
```

### Act 5 — TZ confusion

```yaml
# tz-cron.yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: tz-test
spec:
  schedule: "0 9 * * *"                      # 9h sáng... theo TZ nào?
  jobTemplate:
    spec:
      template:
        spec:
          restartPolicy: OnFailure
          containers:
          - name: echo
            image: busybox
            command: ["sh","-c","date; echo 'Backup time!'"]
```

```bash
kubectl apply -f tz-cron.yaml

kubectl describe cronjob tz-test
# ...
# Schedule:  0 9 * * *       ← K8s hiểu là 9h UTC (= 16h VN)
```

Nếu bạn muốn 9h sáng **VN**: thêm `timeZone`:
```yaml
spec:
  schedule: "0 9 * * *"
  timeZone: "Asia/Ho_Chi_Minh"               # K8s 1.27+
```

```bash
kubectl apply -f tz-cron.yaml

kubectl describe cronjob tz-test
# Time Zone: Asia/Ho_Chi_Minh
```

Nếu K8s < 1.27 (không support `timeZone`): tính ngược "9h VN = 2h UTC" → `schedule: "0 2 * * *"`. Comment kỹ trong YAML.

### Act 6 — Lịch sử tích tụ

```bash
# Sau 10-15 phút chạy CronJob mỗi phút
kubectl get jobs -l cronjob=slow-task
# NAME                    STATUS     AGE
# slow-task-XXXX          Complete   1m
# slow-task-XXXX          Complete   2m
# slow-task-XXXX          Complete   3m
#                                   ← chỉ 3 job success (default limit)
# slow-task-XXXX          Failed     5m
#                                   ← 1 job failed
```

Để giới hạn chặt hơn:
```bash
kubectl patch cronjob slow-task -p '{"spec":{"successfulJobsHistoryLimit":1,"failedJobsHistoryLimit":1}}'
```

### Act 7 — Dọn

```bash
kubectl delete namespace lab12
kubectl config set-context --current --namespace=default
```

### Tóm tắt lab

| Act | Việc | Bài học |
| :---: | --- | --- |
| 1 | HPA v2 với CPU target 50% | Pod cần `requests` cho HPA % |
| 2 | Load → scale up, stop load → scale down | Scale down chậm hơn (stabilization window) |
| 3 | Job với `backoffLimit: 3` fail | Retry có giới hạn, không vô hạn |
| 4 | CronJob `Allow` → concurrent chaos | `Forbid` cho job dài / trọng yếu |
| 5 | Schedule UTC vs TZ user | Set `timeZone` hoặc convert sang UTC |
| 6 | Job cũ tích tụ → giới hạn history | `successfulJobsHistoryLimit` + TTL |
| 7 | Dọn | Clean namespace |

## ✅ Check — bạn hoàn thành k8s-lab!

- [ ] Giải thích được **HPA** = "nhà hàng thuê bồi khi đông, sa thải khi vắng".
- [ ] Biết Pod cần `resources.requests` để HPA tính % CPU/mem.
- [ ] Viết được HPA YAML (v2) với min/max/metrics/behavior.
- [ ] Phân biệt **Job** vs **Deployment** — khi nào dùng cái gì.
- [ ] Hiểu 4 pitfall CronJob: missed runs, concurrent, TZ, history limit.
- [ ] Biết `concurrencyPolicy: Forbid` cho backup / migration.
- [ ] Biết dùng `kubectl create job --from=cronjob/...` để trigger manual.

## 🎓 Tốt nghiệp k8s-lab

Bạn đã đi qua **13 module** (00-12) + lab chaos mỗi module. Nhìn lại bạn giờ biết:

- **Phase 1 (00-09)**: Cluster setup, Pod, Deployment, Service, ConfigMap/Secret, PVC, Ingress, Probe, Debug
- **Phase 2 (10-12)**: Helm, RBAC, HPA/Job

Đây là **95% skill đọc hiểu + deploy app** trong team K8s thực tế. Phần còn lại (service mesh, operator, custom resource, platform engineering) là **advanced** — bạn có nền tảng để tự học tiếp.

### Bước tiếp theo

**Option 1 — Ôn + luyện tay**:
- In [cheat sheet](cheat-sheet.vi.md) ra, deploy lại Vote App từ docker-lab lên K8s cluster của bạn.
- Thi thử CKAD (Certified Kubernetes Application Developer) — nếu muốn chứng chỉ.

**Option 2 — Mở rộng chiều sâu**:
- Đọc lại [docker-lab ROADMAP](https://github.com/nguyentrongoanh/docker-lab/blob/main/ROADMAP.md) để chọn hướng (Platform, Specialization).
- **platform-lab** (sắp có) — GitOps (ArgoCD, Flux), Service Mesh (Istio, Linkerd), Observability (Prometheus, Grafana, Loki), Policy (OPA, Kyverno).
- **data-lab** (sắp có) — database on K8s thật sự, StatefulSet patterns, operator (Postgres, Kafka).
- **security-lab** (sắp có) — network policy, Pod security, secret management (Vault), supply chain.

**Option 3 — Áp dụng ngay**:
- Chọn 1 service cty bạn đang chạy Compose → migrate sang K8s (bắt đầu nhỏ, 1 service không mission-critical).
- Setup managed cluster (EKS/GKE/AKS) cho project cá nhân.

### Về đâu để hỏi

- [Kubernetes Slack](https://slack.k8s.io/) — kênh `#kubernetes-users`, `#kubernetes-novice`.
- [r/kubernetes](https://reddit.com/r/kubernetes) — thảo luận + Q&A.
- [CNCF events](https://www.cncf.io/events/) — KubeCon có talks free trên YouTube.

## 📚 Đọc thêm

- [Kubernetes.io — HPA Walkthrough](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale-walkthrough/)
- [Kubernetes.io — CronJob](https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/)
- [KEDA](https://keda.sh/) — autoscaling dựa trên event (Kafka lag, queue size) thay vì chỉ CPU/mem.
- [crontab.guru](https://crontab.guru/) — test cron expression.
- Book: *"Programming Kubernetes"* (O'Reilly) — nếu muốn viết operator / controller.

---

**Tiếp theo:** [Cheat sheet](cheat-sheet.vi.md) → [Về README](README.vi.md). Sau đó: [docker-lab ROADMAP](https://github.com/nguyentrongoanh/docker-lab/blob/main/ROADMAP.md) để chọn hướng Phase tiếp theo.
