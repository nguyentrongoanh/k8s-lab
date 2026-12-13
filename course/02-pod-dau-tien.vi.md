# 2. Pod đầu tiên — Đơn vị nhỏ nhất của Kubernetes

**Mục tiêu:** Sau module này, bạn **viết được YAML manifest** cho một Pod từ con số 0, chạy nó bằng `kubectl apply`, đọc được trạng thái Pod và container, debug được lỗi `ImagePullBackOff` và `CrashLoopBackOff` bằng `describe` + `logs`, và **tự tay thấy** vì sao Pod đơn thuần không đủ — mở đường cho Deployment ở [Module 03](03-deployment.vi.md). Bạn hiểu rõ Pod ≠ container — Pod là **phòng chung cư** chứa 1 (hoặc vài) container.

Module này **gõ lệnh thật** suốt từ đầu tới cuối. Mở Terminal, verify cluster còn chạy (`kubectl get nodes`), rồi bắt đầu.

## 🤔 Các từ cần biết trước

| Từ | Nghĩa (plain language) |
| --- | --- |
| **Pod** | Đơn vị chạy nhỏ nhất trong K8s. 1 Pod = 1 (hoặc hiếm khi vài) container cùng chia sẻ network + storage. |
| **Manifest** | File YAML mô tả resource K8s. "Đơn đặt hàng" bạn gửi cho control plane. |
| **apiVersion** | Version của API group K8s. Mỗi loại resource có `apiVersion` riêng (Pod → `v1`, Deployment → `apps/v1`). |
| **kind** | Loại resource. `Pod`, `Deployment`, `Service`... |
| **metadata** | Phần "thông tin thẻ căn cước": `name`, `namespace`, `labels`. |
| **spec** | Phần "mô tả mong muốn": container chạy gì, port nào, resource bao nhiêu. |
| **status** | Phần K8s **tự điền** sau khi Pod chạy. `phase`, `containerStatuses`... Bạn **không viết**. |
| **Imperative** | Ra lệnh tức thì bằng `kubectl run`, `kubectl create`. Nhanh, không reproducible. |
| **Declarative** | Viết YAML + `kubectl apply`. Chậm hơn chút nhưng là cách production. |
| **Pod phase** | Trạng thái cấp Pod: `Pending`, `Running`, `Succeeded`, `Failed`, `Unknown`. |
| **Container state** | Trạng thái cấp container trong Pod: `Waiting`, `Running`, `Terminated`. |
| **ImagePullBackOff** | K8s không pull được image (sai tên, private registry, mạng). Backoff = chờ dần tăng giữa các lần retry. |
| **CrashLoopBackOff** | Container start lên rồi crash, K8s restart, lại crash... Lặp vô hạn. |
| **Events** | "Nhật ký" K8s ghi những gì xảy ra với Pod — cực kỳ quan trọng khi debug. |
| **Init container** | Container chạy **trước** container chính. Xong mới tới lượt container chính. |
| **Namespace** | "Thư mục" logic nhóm resource. Mặc định là `default`. |
| **Ephemeral** | "Có thể biến mất bất cứ lúc nào". Pod là ephemeral — delete là mất, không ai thuê lại. |

> [!TIP]
> Bảng này dày — không cần thuộc ngay. Scroll lên tra khi gặp.

## 🏢 Pod là gì — tại sao không phải container

Bạn đã quen `docker run nginx` → nginx chạy ngay. Giờ K8s lại bảo "chạy nginx trong Pod". **Sao phải thêm một lớp nữa?** 

### Analogy — Chung cư và căn hộ

> [!IMPORTANT]
> **Analogy — Pod là phòng chung cư, container là người ở trong phòng**
>
> **Node** = toà chung cư (1 toà có nhiều phòng).
>
> **Pod** = một căn hộ trong toà chung cư. Căn hộ có:
> - **Địa chỉ riêng** (IP của Pod — không trùng với căn khác)
> - **Nội thất riêng** (storage volumes dùng chung trong Pod)
> - **Cửa chính riêng** (network namespace chung — bên trong Pod gọi `localhost` tới nhau)
>
> **Container** = người ở trong căn hộ. Bình thường **1 căn 1 người** (1 Pod 1 container). Hiếm khi có "căn hộ 2 người" (sidecar pattern — ví dụ nginx + log forwarder cùng căn, share nội thất).
>
> **Khi 1 căn hộ có 2 người**, họ dùng chung:
> - Cùng một địa chỉ (cùng IP Pod)
> - Cùng cửa chính (cùng network — gọi `localhost:80` là tới "bạn cùng phòng")
> - Cùng kho (volume mount chung — ghi file ở `/shared`, người kia đọc được)
>
> **Khi delete Pod**, cả căn hộ biến mất — mọi người trong đó biến mất cùng. Không có chuyện "giữ phòng, đổi người" — muốn đổi là xoá phòng, thuê phòng mới.

Pod tồn tại vì K8s muốn group **những container "sinh ra để sống chết cùng nhau"** vào cùng một đơn vị scheduling. Sidecar logger phải chết cùng app nó phục vụ — không có app, logger vô nghĩa. Nếu K8s cho scheduling từng container riêng, 2 container "cùng nhóm" có thể bị đẩy sang 2 node khác nhau → mất ý nghĩa.

### Khi nào Pod có nhiều container (hiếm)

| Pattern | Ví dụ | Có cần thiết? |
| --- | --- | --- |
| **Sidecar** | nginx + log shipper (Fluentd) cùng Pod | 🟡 Có khi muốn log ship trực tiếp |
| **Adapter** | app cũ output format X, adapter chuyển sang format Y | 🟡 Cho legacy |
| **Ambassador** | app connect `localhost:6379`, ambassador proxy sang Redis cluster thật | 🟡 Khi logic connection phức tạp |
| **Init container** | chạy migration DB **trước** khi app start | 🟢 Phổ biến |

Trong **95% trường hợp bạn làm**, 1 Pod = 1 container. Module này focus vào trường hợp phổ biến đó.

### Sơ đồ mental model

```mermaid
flowchart TB
    subgraph Node["Node (toà chung cư)"]
        subgraph Pod1["Pod A (căn hộ 101)"]
            C1[container nginx<br/>listen :80]
        end
        subgraph Pod2["Pod B (căn hộ 102)"]
            C2[container redis<br/>listen :6379]
        end
        subgraph Pod3["Pod C (căn hộ 103 - 2 người)"]
            C3a[container app<br/>:8080]
            C3b[container log-shipper<br/>đọc /var/log/app]
            C3a -.share localhost + volume.-> C3b
        end
    end

    style Node fill:#d4edda,stroke:#155724,color:#000
    style Pod1 fill:#d1ecf1,stroke:#0c5460,color:#000
    style Pod2 fill:#d1ecf1,stroke:#0c5460,color:#000
    style Pod3 fill:#fff3cd,stroke:#856404,color:#000
```

Pod A và Pod B có **IP khác nhau**. Pod C có **2 container cùng chung IP + volume** — đây là pattern sidecar.

## 🧰 `kubectl run` (imperative) vs `kubectl apply` (declarative)

Có **2 cách** tạo Pod. Bạn sẽ dùng cách thứ 2 là chính.

### Cách 1 — `kubectl run` (nhanh, test)

Bạn đã dùng ở [Module 00](00-setup.vi.md):

```bash
kubectl run my-pod --image=nginx:alpine
# pod/my-pod created
```

**Ưu điểm**: 1 dòng, không cần file.

**Nhược điểm**:
- Không ai biết cấu hình chính xác sau này (chỉ có trong shell history).
- Không version control được.
- Không review được trong PR.
- Không áp dụng được "declarative mindset" — mục tiêu học K8s của bạn.

> [!NOTE]
> `kubectl run` ngày xưa có nhiều cờ (`--replicas`, `--port`, `--env`) để tạo Deployment/Service. Từ K8s 1.18+, hầu hết đã bị loại — giờ `kubectl run` chỉ tạo đúng **1 Pod**. Nghĩa là K8s team cố ý **đẩy bạn** dùng YAML.

### Cách 2 — `kubectl apply -f pod.yaml` (production)

Viết file YAML, apply:

```bash
kubectl apply -f pod.yaml
# pod/my-pod created
```

**Ưu điểm**:
- File YAML commit vào Git → ai cũng review được, rollback được.
- Reproducible — 2 tháng sau team khác deploy lại giống hệt.
- Diff dễ — thay version chỉ 1 dòng.
- Là cách **mọi tool production** (Helm, Kustomize, ArgoCD, GitOps) dùng.

**Quy tắc vàng**: **từ Module này trở đi, mọi resource dùng YAML**. `kubectl run` chỉ cho debug Pod một lần (ví dụ pod tạm để test DNS).

## 🎬 Scenario — "Tôi chỉ muốn chạy nginx bằng YAML, không phải `kubectl run`"

**WHO:** Bạn, QA mới học K8s, vừa qua Module 01, cluster OrbStack đang chạy.
**WHAT:** Muốn chạy 1 Pod nginx production-style (declarative YAML, labels đầy đủ, resource limits), lưu vào Git sau này để tái sử dụng.
**WHEN:** Ngay bây giờ, Terminal mở, `~/k8s-lab-02` đã tạo.

Tạo folder lab cho module:

```bash
mkdir -p ~/k8s-lab-02
cd ~/k8s-lab-02
```

Tạo file `pod.yaml`:

```yaml
apiVersion: v1              # Pod thuộc API group core, version v1 (không có prefix)
kind: Pod                   # loại resource — chữ hoa chữ đầu, viết đúng chính tả
metadata:
  name: web-dau-tien        # tên Pod — phải unique trong namespace
  namespace: default        # namespace — nếu bỏ sẽ dùng "default"
  labels:                   # nhãn — key/value tuỳ bạn, dùng để select sau này
    app: web                # app=web → Service/Deployment sẽ match theo label này
    env: lab
spec:                       # phần "mong muốn" — K8s đọc và cố thực hiện
  containers:               # list container (thường 1)
    - name: nginx           # tên container trong Pod — unique trong Pod
      image: nginx:alpine   # image + tag (giống Docker)
      ports:                # chỉ để document — không mở port ra ngoài Pod
        - containerPort: 80 # port container đang listen
          name: http        # tên port — dùng khi Service reference
      resources:            # quota resource — rất quan trọng trong prod
        requests:           # tối thiểu scheduler dành cho Pod
          cpu: "50m"        # 50 milli-CPU = 0.05 core
          memory: "64Mi"    # 64 MiB
        limits:             # tối đa Pod được dùng, vượt → bị OOMKilled
          cpu: "200m"
          memory: "128Mi"
```

### Giải thích thêm từng khối

**`apiVersion` + `kind`**: xác định **loại** resource. K8s có hàng chục `kind`, mỗi `kind` sinh ra ở `apiVersion` khác nhau. Pod là resource lâu đời nhất → ở core group → `v1`. Deployment mới hơn → `apps/v1`. Thuộc cặp này giúp đọc nhanh "đây là gì".

**`metadata.name`**: unique trong namespace. Không thay được sau khi tạo (phải delete + recreate).

**`metadata.labels`**: cực kỳ quan trọng. Labels là cách K8s "nối" các resource với nhau — Service sẽ dùng `selector` để tìm Pod có label match. Thiếu labels → sau này Service không tìm thấy Pod.

**`spec.containers[]`**: list. Mỗi phần tử là 1 container. 95% trường hợp bạn chỉ có 1.

**`containerPort`**: field này **chỉ để document** — không mở port ra ngoài Pod. Kể cả bạn xoá nó, nginx vẫn listen 80. Mục đích: cho người đọc YAML biết "container này nghe port nào", và cho Service reference bằng tên port (`name: http`).

**`resources.requests` vs `limits`**:
- `requests` = mức **đảm bảo**. Scheduler chỉ đặt Pod vào node có đủ `requests` free.
- `limits` = mức **trần**. Dùng quá RAM → OOMKilled. Dùng quá CPU → bị throttle (không kill).
- Nếu bỏ hoàn toàn: Pod có thể "ăn hết" node và kill các Pod khác → gây sự cố production.

> [!IMPORTANT]
> **Thói quen vàng**: luôn đặt `requests` + `limits` cho mọi container, kể cả lab. Bỏ qua ngày hôm nay = thói quen xấu đến production.

### Apply manifest

```bash
kubectl apply -f pod.yaml
# pod/web-dau-tien created
```

Verify:

```bash
kubectl get pods
# NAME            READY   STATUS    RESTARTS   AGE
# web-dau-tien   1/1     Running   0          8s
```

- `READY 1/1` = 1/1 container trong Pod đã ready (passed readiness probe nếu có; nếu không có probe thì = container đã start).
- `STATUS Running` = Pod phase = Running.
- `RESTARTS 0` = container chưa crash lần nào.

## 🔍 Pod lifecycle — 5 phase bạn phải thuộc

Pod có **5 phase cấp Pod**, và mỗi container trong Pod có **3 state cấp container**. Đây là chỗ hay nhầm.

### Pod phase

| Phase | Nghĩa |
| --- | --- |
| **Pending** | Pod đã nhận vào API nhưng chưa chạy. Có thể do: chưa schedule được, đang pull image, init container đang chạy. |
| **Running** | Ít nhất 1 container đang chạy (hoặc đang start/restart). |
| **Succeeded** | Tất cả container exit với code 0 và không restart. Dùng cho Job. |
| **Failed** | Tất cả container đã terminate, ít nhất 1 fail (exit code ≠ 0). |
| **Unknown** | K8s không liên lạc được với node → không biết Pod ra sao. |

### Container state (bên trong Pod phase)

| State | Nghĩa |
| --- | --- |
| **Waiting** | Chưa chạy. Có `reason`: `ContainerCreating`, `ImagePullBackOff`, `CrashLoopBackOff`... |
| **Running** | Process đang chạy trong container. |
| **Terminated** | Đã dừng. Có `reason`: `Completed`, `Error`, `OOMKilled`, `ContainerStatusUnknown`... |

### Khác với Docker lifecycle

Nhắc lại Docker: `created`, `running`, `exited`, `paused`, `dead`. Khái niệm "stop container, giữ writable layer, start lại" — K8s **không có**.

> [!IMPORTANT]
> **Trong K8s, không có `kubectl stop pod`**. Pod chỉ có `delete` (= xoá hẳn). Không ai "pause" rồi "resume" Pod. Thay vì tái sử dụng container (Docker), K8s **tạo mới hoàn toàn** mỗi lần — vì Pod là ephemeral theo thiết kế. Writable layer mất khi Pod delete; muốn giữ data phải dùng Volume (sẽ học ở module sau).

Đây là **mental shift** lớn nhất khi chuyển từ Docker sang K8s. Đừng cố tìm "kubectl start/stop/restart pod" — không có.

### Sơ đồ lifecycle

```mermaid
flowchart LR
    Apply[kubectl apply] --> Pending[Phase: Pending<br/>container: Waiting<br/>reason: ContainerCreating]
    Pending -->|image pulled, container start| Running[Phase: Running<br/>container: Running]
    Running -->|exit 0| Succeeded[Phase: Succeeded<br/>container: Terminated]
    Running -->|exit != 0| Failed[Phase: Failed<br/>container: Terminated]
    Running -->|OOM| OOM[container Terminated<br/>reason: OOMKilled<br/>sẽ restart]
    OOM -->|restart| Running
    Pending -->|image sai| BadImage[container Waiting<br/>reason: ImagePullBackOff]
    Running -->|crash liên tục| Crash[container Waiting<br/>reason: CrashLoopBackOff]

    style Apply fill:#d1ecf1,stroke:#0c5460,color:#000
    style Pending fill:#fff3cd,stroke:#856404,color:#000
    style Running fill:#d4edda,stroke:#155724,color:#000
    style Succeeded fill:#d4edda,stroke:#155724,color:#000
    style Failed fill:#f8d7da,stroke:#721c24,color:#000
    style OOM fill:#f8d7da,stroke:#721c24,color:#000
    style BadImage fill:#f8d7da,stroke:#721c24,color:#000
    style Crash fill:#f8d7da,stroke:#721c24,color:#000
```

## 🔭 `kubectl get` — các format output

Lệnh quan trọng nhất hàng ngày. 5 biến thể cần thuộc:

```bash
kubectl get pods
# NAME            READY   STATUS    RESTARTS   AGE
# web-dau-tien   1/1     Running   0          2m
```

Thêm chi tiết với `-o wide`:

```bash
kubectl get pods -o wide
# NAME            READY   STATUS    ... IP           NODE       NOMINATED NODE   READINESS GATES
# web-dau-tien   1/1     Running   ... 10.42.0.15   orbstack   <none>           <none>
```

- `IP` = IP của Pod (chỉ reach được trong cluster).
- `NODE` = node đang chạy Pod. Trên OrbStack chỉ có 1 node `orbstack`.

Full YAML (xem mọi field, cả `status` K8s điền) — lưu ý section `status` K8s tự điền sau khi Pod chạy:

```bash
kubectl get pod web-dau-tien -o yaml
# ... (phần spec như bạn viết, cộng thêm metadata K8s sinh: uid, resourceVersion, creationTimestamp)
# status:
#   phase: Running
#   podIP: 10.42.0.15
#   containerStatuses:
#     - name: nginx
#       state: { running: { startedAt: ... } }
#       ready: true
#       restartCount: 0
```

Với `jq` (JSON): `kubectl get pod web-dau-tien -o json | jq '.status.phase'` → `"Running"`.

Thêm 3 biến thể hữu ích:

```bash
kubectl get pods,services,deployments      # nhiều kind cùng lúc
kubectl get pods -l app=web                # filter bằng label
kubectl get pods -w                        # watch realtime, Ctrl+C thoát
```

## 🔬 `kubectl describe` — công cụ debug số 1

`get` cho bạn 1-dòng tóm tắt. `describe` cho bạn **tất cả** + **events**.

```bash
kubectl describe pod web-dau-tien
# Name:         web-dau-tien
# Namespace:    default
# Node:         orbstack/192.168.x.x
# Labels:       app=web, env=lab
# Status:       Running
# IP:           10.42.0.15
# Containers:
#   nginx:
#     Image:         nginx:alpine
#     Port:          80/TCP
#     State:         Running (Started: ...)
#     Ready:         True
#     Restart Count: 0
#     Limits:        cpu=200m memory=128Mi
#     Requests:      cpu=50m  memory=64Mi
# Events:
#   Type    Reason     Age   From               Message
#   ----    ------     ----  ----               -------
#   Normal  Scheduled  2m    default-scheduler  Successfully assigned default/web-dau-tien to orbstack
#   Normal  Pulling    2m    kubelet            Pulling image "nginx:alpine"
#   Normal  Pulled     2m    kubelet            Successfully pulled image "nginx:alpine" in 1.2s
#   Normal  Created    2m    kubelet            Created container nginx
#   Normal  Started    2m    kubelet            Started container nginx
```

> [!IMPORTANT]
> **Khi debug, scroll xuống `Events:` trước**. 80% lỗi Pod được giải chỉ bằng đọc Events — K8s ghi rõ "Pulling image X failed", "Container crashed exit 1", "OOMKilled", "Insufficient cpu"... Đừng bỏ qua phần này.

## 📜 `kubectl logs` — đọc log container

Giống Docker, với extra flags quan trọng:

```bash
kubectl logs web-dau-tien              # stdout + stderr
kubectl logs -f web-dau-tien           # follow realtime, Ctrl+C thoát
kubectl logs web-dau-tien -c nginx     # multi-container: chọn container
kubectl logs web-dau-tien --previous   # log instance TRƯỚC khi crash — vàng với CrashLoopBackOff
kubectl logs web-dau-tien --tail=50    # 50 dòng cuối
kubectl logs web-dau-tien --since=5m   # 5 phút gần nhất
```

> [!TIP]
> Với **CrashLoopBackOff**, `kubectl logs <pod>` thường **trống** vì container vừa start đã chết → chưa kịp log. Dùng `kubectl logs <pod> --previous` để xem log của **lần crash trước** — đó là nơi có clue.

## 🚪 `kubectl exec` — vào trong Pod

```bash
kubectl exec -it web-dau-tien -- sh
# / #
```

- `-it` = interactive + tty (giống Docker).
- `--` tách giữa flag của `kubectl` và command chạy trong container.
- `sh` = shell (nginx:alpine không có bash — dùng sh).

Trong Pod:

```sh
/ # curl -s localhost:80 | head -3
# <!DOCTYPE html>
# <html>
# <head>
/ # cat /etc/hostname
# web-dau-tien      ← tên hostname = tên Pod
/ # exit
```

Chạy 1 lệnh không vào shell:

```bash
kubectl exec web-dau-tien -- ls /usr/share/nginx/html
# 50x.html
# index.html
```

Multi-container Pod — chỉ định container:

```bash
kubectl exec -it web-dau-tien -c nginx -- sh
```

## 🎬 Scenario — "App crash không log — tại sao kubectl logs trống?"

**WHO:** Linh, QA, deploy Pod chạy script Python startup.
**WHAT:** Pod status `CrashLoopBackOff`, `kubectl logs mypod` trả về **trống rỗng**. Linh nghĩ "app chưa kịp log gì".
**WHEN:** 3h chiều, trước release lúc 5h.

**Chẩn đoán**: khi Pod CrashLoopBackOff, container vừa start xong đã chết → instance **hiện tại** mới (đang Waiting) → chưa có log. Log của **instance trước** (đã chết) mới có nội dung. Giải: dùng `--previous`:

```bash
kubectl logs mypod --previous
# Traceback (most recent call last):
#   File "/app/main.py", line 3, in <module>
#     import redis
# ModuleNotFoundError: No module named 'redis'
```

Đúng rồi — Linh quên `pip install redis` trong Dockerfile. 5 phút rebuild + apply, xong trước 5h.

> [!TIP]
> **Rule**: với CrashLoopBackOff, LUÔN LUÔN `--previous` là lệnh thứ 2 sau `describe`. Đừng kết luận "app không log" chỉ vì `logs` trống.

## 💣 `kubectl delete pod` — và phát hiện "không ai thuê lại"

```bash
kubectl delete pod web-dau-tien
# pod "web-dau-tien" deleted

kubectl get pods
# No resources found in default namespace.
```

Pod **biến mất vĩnh viễn**. Không ai tự tạo lại.

Đây là **điểm mấu chốt**. Nếu bạn:
- Deploy 1 Pod duy nhất.
- Pod crash hoặc bị delete.
- **Không có gì** tự tạo lại.
- Service offline cho tới khi bạn `kubectl apply -f pod.yaml` lại bằng tay.

> [!CAUTION]
> **Pod KHÔNG tự heal**. Đây là lý do production **không ai deploy Pod trực tiếp**. Họ deploy **Deployment** — Deployment là "giám đốc nhân sự" đảm bảo luôn có X bản Pod sống. Pod chết, Deployment tự thuê Pod mới. Bạn sẽ học Deployment ở [Module 03](03-deployment.vi.md).

## ⚡ Init container — chạy "trước" container chính

Đôi khi app cần chuẩn bị gì đó (migration DB, download config, chờ service khác ready) **trước** khi start. Init container làm việc đó.

Ví dụ snippet YAML (chỉ phần khác):

```yaml
spec:
  initContainers:              # chạy TRƯỚC containers
    - name: wait-ready
      image: busybox:1.36
      command: ["sh", "-c", "echo 'Chuẩn bị...'; sleep 5; echo 'Xong!'"]
  containers:                  # chạy SAU khi init container exit 0
    - name: nginx
      image: nginx:alpine
```

Status trong lúc init chạy: `Init:0/1` → sau init xong chuyển `Running`. Nếu init fail (exit ≠ 0) → Pod không bao giờ chạy main container. Debug: `kubectl logs POD -c wait-ready`.

> [!NOTE]
> Init container hữu ích khi: chờ DB migration, download assets, chờ service khác lên, set permission file. Nhiều init container chạy **tuần tự** (1 xong mới tới 2), khác containers chính chạy **song song**.

## 🧰 Cheat sheet lệnh module

| Việc muốn làm | Lệnh |
|---|---|
| Apply manifest | `kubectl apply -f pod.yaml` |
| List Pod | `kubectl get pods` |
| List Pod + IP + Node | `kubectl get pods -o wide` |
| Xem full YAML | `kubectl get pod NAME -o yaml` |
| Xem chi tiết + Events | `kubectl describe pod NAME` |
| Xem log | `kubectl logs NAME` |
| Follow log | `kubectl logs -f NAME` |
| Log instance trước (crash) | `kubectl logs NAME --previous` |
| Log container cụ thể trong multi-container | `kubectl logs NAME -c CONTAINER` |
| Exec shell | `kubectl exec -it NAME -- sh` |
| Chạy 1 lệnh | `kubectl exec NAME -- ls /tmp` |
| Xoá Pod | `kubectl delete pod NAME` |
| Xoá bằng file | `kubectl delete -f pod.yaml` |
| Watch realtime | `kubectl get pods -w` |

## 🧪 Lab chaos — "Pod đầu tiên, và những lần cứu hỏa"

Tình huống: bạn được giao deploy một Pod nginx cho demo. Chuyện đi vòng.

### Act 1 — Pod đầu tiên apply thành công (gieo niềm tin giả)

Vào folder lab:

```bash
mkdir -p ~/k8s-lab-02 && cd ~/k8s-lab-02
```

Tạo `web-pod.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web
  labels:
    app: web
spec:
  containers:
    - name: nginx
      image: nginx:alpine
      ports:
        - containerPort: 80
      resources:
        requests:
          cpu: "50m"
          memory: "64Mi"
        limits:
          cpu: "200m"
          memory: "128Mi"
```

Apply + verify:

```bash
kubectl apply -f web-pod.yaml
kubectl get pods
# NAME   READY   STATUS    RESTARTS   AGE
# web    1/1     Running   0          8s
```

Vào Pod test:

```bash
kubectl exec -it web -- sh
/ # curl -s localhost:80 | head -1
# <!DOCTYPE html>
/ # exit
```

🟢 Ổn. Nhưng chưa expose ra ngoài (sẽ làm ở Module 04). Bạn hài lòng, đi họp.

### Act 2 — Pod stuck ImagePullBackOff

Về từ họp, team khác nhắn: "Deploy luôn image internal `backend:v2` giùm tao." Bạn copy manifest cũ, đổi image:

```yaml
# backend-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: backend
  labels:
    app: backend
spec:
  containers:
    - name: backend
      image: internal-registry.co/backend:v2   # 🤔 chưa biết có thật không
      resources:
        requests: {cpu: "100m", memory: "128Mi"}
        limits:   {cpu: "500m", memory: "256Mi"}
```

```bash
kubectl apply -f backend-pod.yaml
kubectl get pods
# NAME      READY   STATUS             RESTARTS   AGE
# backend   0/1     ErrImagePull       0          10s
# web       1/1     Running            0          15m
```

Sau 30 giây:

```bash
kubectl get pods
# NAME      READY   STATUS             RESTARTS   AGE
# backend   0/1     ImagePullBackOff   0          45s
```

**ImagePullBackOff** — K8s thử pull image fail, chờ exponential backoff rồi retry.

**Điều tra**:

```bash
kubectl describe pod backend
# ... (cuối)
# Events:
#   Normal   Scheduled  45s  default-scheduler  Successfully assigned default/backend to orbstack
#   Warning  Failed     40s  kubelet            Failed to pull image "internal-registry.co/backend:v2":
#                                                rpc error: code = Unknown desc = failed to resolve reference
#                                                "internal-registry.co/backend:v2": failed to do request:
#                                                dial tcp: lookup internal-registry.co: no such host
#   Warning  Failed     40s  kubelet            Error: ErrImagePull
#   Normal   BackOff    30s  kubelet            Back-off pulling image "internal-registry.co/backend:v2"
```

`no such host` — registry không tồn tại. Có thể: sai tên, chưa setup credentials, chưa VPN.

Giả sử đồng nghiệp xin lỗi: "Nhầm, image là `nginx:1.27-alpine` thôi, demo quick".

**Fix**: edit YAML, apply lại:

```yaml
      image: nginx:1.27-alpine
```

```bash
kubectl apply -f backend-pod.yaml
# pod/backend configured    ← K8s detect diff, update
kubectl get pods
# NAME      READY   STATUS    RESTARTS   AGE
# backend   1/1     Running   0          2m
```

> [!TIP]
> Khi debug `ImagePullBackOff`, 4 nguyên nhân phổ biến: (1) sai tên image, (2) sai tag (image tồn tại nhưng tag không), (3) private registry chưa `imagePullSecrets`, (4) mạng không tới được registry. `describe` + xem Events luôn chỉ rõ cái nào.

### Act 3 — Pod CrashLoopBackOff — logs trống rỗng?!

Team khác lại nhờ: "Chạy giúp script này trong Pod, in ra hello world." Bạn làm:

```yaml
# bad-script-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: bad-script
spec:
  containers:
    - name: runner
      image: busybox:1.36
      command: ["sh", "-c"]
      args:
        - "echo hello && exit 1"     # 🤔 exit 1 — crash cố ý
      resources:
        requests: {cpu: "10m", memory: "16Mi"}
        limits:   {cpu: "50m", memory: "32Mi"}
  restartPolicy: Always              # mặc định — crash là restart
```

```bash
kubectl apply -f bad-script-pod.yaml
# Chờ 30 giây
kubectl get pods
# NAME         READY   STATUS             RESTARTS   AGE
# bad-script   0/1     CrashLoopBackOff   4          90s
```

**CrashLoopBackOff**. Restart đã 4 lần. K8s exponential backoff: lần 1 = 10s, lần 2 = 20s, lần 3 = 40s, lần 4 = 80s... tối đa 5 phút giữa các lần.

Debug reflex: `logs`:

```bash
kubectl logs bad-script
# (trống — vì container vừa start chưa kịp in gì... hoặc container đã restart)
```

Logs trống! **Đúng lúc dùng `--previous`**:

```bash
kubectl logs bad-script --previous
# hello                    ← log của instance trước khi chết
```

A ha — script có in `hello` rồi mới `exit 1`. `describe` xác nhận:

```bash
kubectl describe pod bad-script
# ...
# Last State:     Terminated
#   Reason:       Error
#   Exit Code:    1
#   Started:      ...
#   Finished:     ...
# Events:
#   ...
#   Warning  BackOff  1m  kubelet  Back-off restarting failed container runner
```

Exit code 1 = app lỗi.

Fix: sửa script không `exit 1`:

```yaml
      args:
        - "echo hello && sleep 3600"      # chạy, giữ sống 1 giờ
```

Apply lại:

```bash
kubectl apply -f bad-script-pod.yaml
# pod/bad-script configured
```

Tuy nhiên container đang CrashLoopBackOff — K8s **không tự khởi động lại image mới** ngay (phải chờ container cũ exit hoặc bạn delete). Để nhanh:

```bash
kubectl delete pod bad-script
kubectl apply -f bad-script-pod.yaml
kubectl get pods
# bad-script   1/1   Running   0   5s   ✅
```

> [!IMPORTANT]
> `kubectl apply` thay YAML trong etcd, nhưng với **Pod đơn lẻ** đang CrashLoopBackOff, K8s không guarantee restart ngay với image mới. Pattern an toàn: delete + apply lại. (Với Deployment thì khác — rolling update tự xử lý.)

### Act 4 — Delete Pod, thấy nothing happens

Bạn test tiếp: delete Pod `web` ban đầu, xem K8s làm gì:

```bash
kubectl delete pod web
# pod "web" deleted

kubectl get pods
# NAME         READY   STATUS    RESTARTS   AGE
# backend      1/1     Running   0          10m
# bad-script   1/1     Running   0          2m
# ... (không có web)
```

**`web` biến mất vĩnh viễn**. Không ai tạo lại.

Nếu đây là production và app xoá nhầm là service `web` → **outage**. Phải `kubectl apply -f web-pod.yaml` lại bằng tay.

```bash
kubectl apply -f web-pod.yaml
kubectl get pods
# web   1/1   Running   0   5s
```

> [!CAUTION]
> **Pod là ephemeral**. Pod chết (crash không restart được, delete, node down) = biến mất. Trong [Module 03](03-deployment.vi.md), Deployment sẽ giải vấn đề này: bạn khai báo "muốn 3 bản `web`" → Deployment đảm bảo luôn có 3 bản, bất kể Pod biến mất lý do gì. Đây là lý do production **không ai dùng Pod YAML trực tiếp**.

### Act 5 — Pod 2 container (sidecar) — share hay không share?

Để thấy "căn hộ 2 người" dùng chung gì, tạo Pod có 2 container:

```yaml
# sidecar-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: duo
spec:
  shareProcessNamespace: false        # mặc định — KHÔNG share PID namespace
  containers:
    - name: nginx
      image: nginx:alpine
      resources:
        requests: {cpu: "50m", memory: "64Mi"}
        limits:   {cpu: "200m", memory: "128Mi"}
    - name: helper
      image: busybox:1.36
      command: ["sh", "-c", "sleep 3600"]
      resources:
        requests: {cpu: "10m", memory: "16Mi"}
        limits:   {cpu: "50m", memory: "32Mi"}
```

```bash
kubectl apply -f sidecar-pod.yaml
kubectl get pod duo
# NAME   READY   STATUS    RESTARTS   AGE
# duo    2/2     Running   0          10s        ← 2/2 = 2 container ready
```

**Test 1 — share network (localhost)**: vào helper, curl tới nginx:

```bash
kubectl exec -it duo -c helper -- sh
/ # wget -qO- localhost:80 | head -1
# <!DOCTYPE html>
/ # exit
```

helper gọi `localhost:80` → **tới nginx bạn cùng Pod**. Vì 2 container share **network namespace**.

**Test 2 — share PID?** Vào helper:

```bash
kubectl exec -it duo -c helper -- sh
/ # ps aux
# PID   USER     COMMAND
# 1     root     sh -c sleep 3600
# ...
# (KHÔNG thấy process nginx)
/ # exit
```

Không thấy process nginx! Vì `shareProcessNamespace: false` (mặc định) → 2 container KHÔNG share PID. Helper không biết nginx tồn tại ở cấp process.

**Bật PID share**:

```yaml
spec:
  shareProcessNamespace: true          # bật share PID
  containers:
    ...
```

Delete + apply:

```bash
kubectl delete pod duo
kubectl apply -f sidecar-pod.yaml
kubectl exec -it duo -c helper -- sh
/ # ps aux
# PID   USER     COMMAND
# 1     root     /pause                          ← pause container của K8s
# 7     root     nginx: master process ...       ← THẤY nginx!
# 8     nginx    nginx: worker process
# ...
# 20    root     sh -c sleep 3600
```

Bây giờ helper **thấy** nginx process.

> [!NOTE]
> Share PID hữu ích khi sidecar cần debug/signal process khác trong Pod (vd: gửi SIGUSR1 cho nginx để reload). Nhưng bật cũng là **giảm cô lập**, nên mặc định tắt. 95% trường hợp không cần.

### Act 6 — Dọn dẹp

```bash
kubectl delete pod web backend bad-script duo
# pod "web" deleted
# pod "backend" deleted
# pod "bad-script" deleted
# pod "duo" deleted

kubectl get pods
# No resources found in default namespace.
```

Hoặc dùng file:

```bash
kubectl delete -f web-pod.yaml -f backend-pod.yaml -f bad-script-pod.yaml -f sidecar-pod.yaml
```

Hoặc xoá tất cả theo label (nếu bạn có đặt label `env=lab`):

```bash
kubectl delete pods -l env=lab
```

### Act 7 — Reflection

Trong Notes, viết:

1. Khi Pod bạn stuck `ImagePullBackOff`, lệnh đầu tiên bạn chạy là gì? **Vì sao chọn lệnh đó?**
2. Khi `kubectl logs POD` trống nhưng Pod đang CrashLoopBackOff, bạn làm gì tiếp?
3. Nếu bạn deploy 1 Pod (không Deployment) cho production service, 3 rủi ro bạn sẽ gặp là gì?
4. Giải thích bằng lời: tại sao K8s không có `kubectl stop pod`? Khác với Docker ra sao?

Trả lời trôi chảy = thấm module.

## 🚑 Pod stuck — ma trận chẩn đoán nhanh

| STATUS | Nguyên nhân phổ biến | Lệnh đầu tiên |
|---|---|---|
| `Pending` | Scheduler chưa đặt được: hết CPU/RAM, taint, nodeSelector sai | `kubectl describe pod` → Events |
| `ContainerCreating` | Đang pull image, mount volume, setup network | `kubectl describe` nếu > 1 phút |
| `ImagePullBackOff` / `ErrImagePull` | Image sai tên/tag, registry không tới được, thiếu credentials | `kubectl describe` → Events |
| `CrashLoopBackOff` | App start → crash → restart → lặp | `kubectl logs POD --previous` |
| `Running` nhưng `0/1 Ready` | Readiness probe fail (sẽ học probe sau) | `kubectl describe` → probe events |
| `OOMKilled` (trong `Last State`) | Container vượt memory limit | Tăng `limits.memory` hoặc fix leak |
| `Error` (exit code ≠ 0) | App exit vì lỗi logic | `kubectl logs --previous` |
| `Completed` | Container exit 0 (xong việc) — bình thường với Job | — |

## ✅ Check — sẵn sàng cho Module 03?

- [ ] Bạn viết được Pod YAML từ đầu không cần copy-paste, nhớ 4 field gốc (`apiVersion`, `kind`, `metadata`, `spec.containers[]`).
- [ ] Bạn phân biệt được **Pod phase** (`Running`, `Pending`...) và **container state** (`Waiting`, `Running`, `Terminated`).
- [ ] Bạn biết tại sao `kubectl logs POD` trống khi Pod `CrashLoopBackOff` → dùng `--previous`.
- [ ] Bạn giải thích được vì sao `kubectl describe` là công cụ debug số 1 (vì có `Events`).
- [ ] Bạn tạo được chủ động 1 lỗi `ImagePullBackOff` và 1 lỗi `CrashLoopBackOff`, và biết fix từng cái.
- [ ] Bạn hiểu **Pod ephemeral**: delete = biến mất, không tự thuê lại.
- [ ] Bạn biết **khi nào** cần multi-container Pod (sidecar/init) và khi nào không.
- [ ] Bạn cảm thấy "thiếu thiếu" — vì Pod đơn lẻ không self-heal, không scale, không update. (Đó là cue cho Module 03.)

Pass hết → [Module 03 — Deployment](03-deployment.vi.md) giải tất cả vấn đề trên.

## 📚 Đọc thêm

- [Kubernetes.io — Pod Overview](https://kubernetes.io/docs/concepts/workloads/pods/) — chính thức.
- [Kubernetes.io — Pod Lifecycle](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/) — chi tiết phase và state.
- [Kubernetes.io — Init Containers](https://kubernetes.io/docs/concepts/workloads/pods/init-containers/) — khi nào và dùng ra sao.
- [kubectl logs reference](https://kubernetes.io/docs/reference/generated/kubectl/kubectl-commands#logs) — mọi flag của `logs`.
- [Debug Pods](https://kubernetes.io/docs/tasks/debug/debug-application/debug-pods/) — official troubleshooting guide.

---

**Tiếp theo:** [Module 03 — Deployment](03-deployment.vi.md)
