# 6. Volume và PersistentVolumeClaim — data sống qua Pod chết

**Mục tiêu:** Sau module này, bạn **không mất data** khi Pod bị kill, rescheduled sang node khác, hay Deployment rollout. Bạn phân biệt được **Volume Docker** (phòng 1 máy) vs **PV/PVC K8s** (kho chung multi-node). Bạn tạo được **PersistentVolumeClaim**, mount vào Pod, viết file, xoá Pod, mount lại từ Pod mới và **thấy file còn nguyên**. Cuối cùng, bạn biết `Delete` vs `Retain` reclaim policy khác nhau thế nào, và vì sao **reclaim policy sai** có thể xoá hết data prod chỉ bằng lệnh `kubectl delete pvc`.

## 🤔 Các từ cần biết trước

| Từ | Nghĩa (plain language) |
| --- | --- |
| **Volume (Pod-level)** | Thư mục "gắn" vào container trong Pod. Có nhiều loại: `emptyDir`, `hostPath`, `configMap`, `secret`, `persistentVolumeClaim`, ... |
| **emptyDir** | Thư mục **rỗng** tạo khi Pod sinh, **xoá khi Pod chết**. Chỉ dùng cho cache / tmp / chia sẻ giữa containers trong cùng Pod. |
| **hostPath** | Mount thư mục của **node** (máy host) vào Pod. Pod move sang node khác = mất. Dev only. |
| **PersistentVolume (PV)** | "Miếng đĩa thật" trong cluster. Có capacity, có vị trí (NFS, EBS, local-path, ...). Cluster-level, không thuộc namespace. |
| **PersistentVolumeClaim (PVC)** | "Đơn xin thuê" PV. Namespace-level. Pod reference PVC, không reference PV trực tiếp. |
| **StorageClass (SC)** | "Khuôn" để tự tạo PV. Mỗi SC trỏ tới 1 storage provisioner (local-path, AWS EBS, Azure Disk, ...). |
| **Static provisioning** | Admin tạo PV sẵn. PVC bind vào. Ít linh hoạt. |
| **Dynamic provisioning** | PVC yêu cầu → SC tự tạo PV mới. Default trong hầu hết cluster hiện nay. |
| **Access mode** | PV cho phép mount thế nào: `RWO` (1 node), `RWX` (nhiều node), `ROX` (nhiều node read-only). |
| **Reclaim policy** | Khi xoá PVC, PV phải làm gì: `Delete` (xoá PV + storage thật), `Retain` (giữ PV, data còn). |
| **StatefulSet** | Workload controller cho app có state (DB, Kafka). Guarantees ổn định về tên Pod + storage từng replica. Khác Deployment. |

## 🔁 Recap — Volume Docker bạn đã học

Trong [docker-lab module 05](https://github.com/nguyentrongoanh/docker-lab/blob/main/course/05-volume-va-du-lieu.vi.md), bạn đã học:
- Container writable layer mất khi container xoá.
- **Named volume** = "hộc đồ chung" Docker quản lý; container mount vào, container đi, volume ở lại.
- **Bind mount** = thư mục Mac bạn, Docker container nhìn thấy.

Đúng — nhưng tất cả chỉ ở trên **1 máy**. Volume nằm trong VM Linux của OrbStack trên MacBook bạn. Chuyển app sang server khác = phải chép volume qua.

Trong K8s, câu chuyện khác.

## 🔥 Vấn đề — Pod có thể move sang node khác

Trong cluster K8s production, bạn có 3-50 node. Pod `database` đang chạy node A. Node A đột ngột reboot (kernel panic, maintenance, out-of-memory). K8s detect node unhealthy → **reschedule Pod sang node B**.

Nếu Pod `database` ghi data vào thư mục local của node A (ví dụ `hostPath: /data/postgres`), lúc chạy ở node B:
- `/data/postgres` trên node B **rỗng** (hoặc chứa data cũ của Pod khác).
- Pod mất toàn bộ data.

**🎬 Scenario — "Postgres cluster move node, DB rỗng trơn"**

**WHO**: Dev Supermomos  
**WHAT**: Deployment `postgres` dùng Volume `hostPath: /data/pg`  
**WHEN**: Thứ Năm 2h sáng, Node 1 crash vì kernel bug

K8s thấy Node 1 NotReady → mark Pod `postgres-xxx` là lost → scheduler tạo Pod mới trên Node 2. Pod mới start trên Node 2:
- Postgres thấy `/var/lib/postgresql/data` **rỗng** (vì `/data/pg` của Node 2 khác Node 1).
- Postgres initdb → tạo cluster MỚI → **mất toàn bộ data cũ**.
- App connect vào → user table trống, order table trống → user mất tiền.

Sáng ra, team check: data Node 1 vẫn còn (nếu đĩa chưa chết), nhưng app đã "nghĩ" DB mới là canonical → merge rất đau.

> [!CAUTION]
> `hostPath` **không an toàn** cho data quan trọng. Chỉ dùng để debug / dev / mount file system node (ví dụ monitoring agent). Prod → luôn dùng **PV với storage shared qua network** (EBS, NFS, Ceph, cloud disk tách khỏi node).

## 🏢 Analogy — tủ đồ phòng trọ vs kho lưu trữ công cộng

> [!IMPORTANT]
> **Docker Volume = tủ đồ trong phòng trọ**
>
> Bạn thuê phòng 101, mua tủ đồ, để đồ vào. Đồ **ở phòng 101**. Chuyển sang phòng 202 cùng toà → phải vác tủ theo. Chuyển sang toà khác → thêm công. Toà cháy → mất.
>
> **PV K8s = kho lưu trữ công cộng của cả thành phố**
>
> Thành phố có kho chung (AWS EBS, Azure Disk, on-prem NAS). Bạn đến quầy, nộp **phiếu thuê kho** (PVC) nêu "tôi cần 10GB, cho đọc ghi". Nhân viên kho cấp cho bạn 1 ngăn (PV). Bạn ở phòng 101 → gắn ngăn vào; chuyển phòng 202 → **gắn CÙNG ngăn đó vào phòng mới**. Đổi phòng, đổi toà — đồ trong ngăn kho vẫn nguyên, vì kho không nằm trong phòng, nằm ở chỗ chung của thành phố.
>
> **PVC = phiếu thuê kho** của bạn. **PV = ngăn kho thật**. **StorageClass = loại hợp đồng thuê** (ngăn SSD, ngăn HDD, ngăn NFS multi-tenant).

```mermaid
flowchart LR
    Pod1[Pod trên Node A] -->|mount qua PVC| PVC[PersistentVolumeClaim<br/>my-data<br/>10Gi RWO]
    PVC -->|bind với| PV[(PersistentVolume<br/>pv-xxx<br/>10Gi, local-path)]
    PV -.->|storage thật| Disk[Disk / EBS / NFS<br/>độc lập với node]

    Node1[Node A chết] -.->|K8s reschedule| Pod2[Pod trên Node B]
    Pod2 -->|mount cùng PVC| PVC

    style Pod1 fill:#f8d7da,stroke:#721c24,color:#000
    style Pod2 fill:#d4edda,stroke:#155724,color:#000
    style PVC fill:#fff3cd,stroke:#856404,color:#000
    style PV fill:#d1ecf1,stroke:#0c5460,color:#000
    style Disk fill:#e2e3e5,stroke:#383d41,color:#000
```

Pod A chết. Pod B start trên node khác. Cả hai cùng mount qua PVC → cùng point tới PV → cùng data. Chỉ cần storage backend hỗ trợ (ví dụ EBS gắn/tháo được giữa EC2).

## 🎨 Các kiểu Volume trong K8s — bảng chọn

| Loại volume | Dùng khi | Pod chết thì sao | Pod move node thì sao |
|---|---|---|---|
| `emptyDir` | Cache tạm, chia sẻ giữa 2 containers trong 1 Pod | Mất hết | Mất hết |
| `emptyDir.medium: Memory` | Tmp siêu nhanh (tmpfs RAM) | Mất hết | Mất hết |
| `hostPath` | Monitoring agent đọc `/var/log` của node | Còn trên node đó | Mất (đi node mới) |
| `configMap` | Config file read-only (Module 05) | File là reference ConfigMap | OK (ConfigMap cluster-wide) |
| `secret` | Secret file read-only (Module 05) | Tương tự | OK |
| `persistentVolumeClaim` | Data persistent thật sự (DB, uploads, cache lớn) | Còn trong PV | Còn trong PV (nếu storage backend hỗ trợ) |
| `projected` | Gộp nhiều configMap/secret/downwardAPI vào 1 mount | Tương tự các cái trên | Tương tự |
| `downwardAPI` | Pod cần đọc metadata của chính mình (tên, labels, IP) | Reload | Reload |

Module này tập trung vào **PVC** — loại quan trọng nhất cho stateful workload.

## 🧱 Static vs Dynamic provisioning

### Static — admin tạo PV trước

Sysadmin tạo 10 PV, mỗi cái 100GB. User tạo PVC → K8s chọn PV phù hợp bind. Hết PV → PVC pending.

```yaml
# PV admin tạo trước
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv-pool-001
spec:
  capacity:
    storage: 100Gi                   # dung lượng
  accessModes: [ReadWriteOnce]       # chỉ 1 node mount được
  persistentVolumeReclaimPolicy: Retain   # giữ data khi PVC xoá
  storageClassName: manual           # tag để PVC match
  hostPath:
    path: /mnt/data/pool-001         # chỉ dev; prod dùng nfs/csi/cloud disk
```

Phức tạp, ít dùng ngày nay.

### Dynamic — StorageClass tự provision

Admin cài **CSI driver** + tạo **StorageClass**. User tạo PVC gắn StorageClass → K8s tự gọi driver tạo PV mới + bind. Không cần tạo PV tay.

```bash
kubectl get storageclass
# NAME                   PROVISIONER             RECLAIMPOLICY   VOLUMEBINDINGMODE      AGE
# local-path (default)   rancher.io/local-path   Delete          WaitForFirstConsumer   10d
```

Trên OrbStack có sẵn `local-path` (k3s default) — provisioner `rancher.io/local-path` tạo thư mục trong VM Linux, mount vào Pod.

> [!NOTE]
> Trên cloud managed K8s:
> - **EKS**: `gp3` (EBS) default. RWO. Mỗi PV = 1 EBS volume gắn/tháo giữa EC2 node.
> - **GKE**: `standard-rwo` (pd-balanced) default. Tương tự.
> - **AKS**: `managed-csi` (Azure Disk) default.
>
> Muốn multi-node (RWX) → cần `efs.csi.aws.com`, `filestore.csi.storage.gke.io`, `azurefile-csi` (bộ nhớ NFS-like).

## 🎫 Access modes — AI đọc/ghi được

| Mode | Viết tắt | Ý nghĩa | Backend thường dùng |
|---|---|---|---|
| `ReadWriteOnce` | RWO | 1 node mount để đọc+ghi | EBS, Azure Disk, GCE PD, local-path |
| `ReadOnlyMany` | ROX | Nhiều node mount, chỉ đọc | NFS read-only mount |
| `ReadWriteMany` | RWX | Nhiều node mount, đọc+ghi | EFS, Azure File, NFS, CephFS |
| `ReadWriteOncePod` (K8s 1.22+) | RWOP | Chỉ **1 Pod** mount (chặt hơn RWO) | Một số CSI driver hỗ trợ |

> [!IMPORTANT]
> **RWO ≠ "1 Pod"**. RWO = 1 **node**. Nếu 2 Pod cùng schedule 1 node → vẫn mount được. 2 Pod 2 node → Pod 2 kẹt Pending với `MultiAttachError`. Để chặt hơn: dùng `RWOP` (yêu cầu CSI driver hỗ trợ).

## 🔄 Workflow — PV sinh ra thế nào

```mermaid
flowchart TD
    U[Bạn:<br/>kubectl apply PVC] --> PVC[PVC created<br/>status: Pending]
    PVC --> SC{Có<br/>storageClassName?}
    SC -->|Có, dynamic| CSI[CSI driver<br/>tạo PV + storage thật]
    CSI --> PV[PV created<br/>status: Bound]
    SC -->|Không, static| Match[Scheduler tìm PV<br/>match size + accessMode]
    Match --> Bind[PV bind với PVC]
    Bind --> PV
    PV --> Pod[Pod mount PVC<br/>→ PV → disk]

    style PVC fill:#fff3cd,stroke:#856404,color:#000
    style CSI fill:#d1ecf1,stroke:#0c5460,color:#000
    style PV fill:#d4edda,stroke:#155724,color:#000
    style Pod fill:#d4edda,stroke:#155724,color:#000
```

Với `WaitForFirstConsumer` (volume binding mode), PVC đợi **cho đến khi** có Pod sử dụng → mới trigger CSI tạo PV. Lợi ích: PV được tạo ở zone gần Pod → tránh cross-AZ latency + cost.

## 📝 YAML pattern — PVC + Pod

### PVC

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: app-data                     # tên PVC, Pod sẽ reference
spec:
  accessModes:
  - ReadWriteOnce                    # 1 node mount; đủ cho hầu hết use case single-pod
  resources:
    requests:
      storage: 1Gi                   # yêu cầu 1GB. K8s cấp >= 1GB (có thể hơn).
  storageClassName: local-path       # trên OrbStack. Prod có thể bỏ → dùng default SC.
```

Apply:

```bash
kubectl apply -f pvc.yaml
# persistentvolumeclaim/app-data created

kubectl get pvc
# NAME       STATUS    VOLUME    CAPACITY   ACCESS MODES   STORAGECLASS   AGE
# app-data   Pending                                       local-path     5s
```

`Pending` bình thường nếu SC là `WaitForFirstConsumer` — đợi Pod.

### Pod mount PVC

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: writer
spec:
  containers:
  - name: app
    image: alpine:3.19
    command: ["sh", "-c"]
    args:                            # viết timestamp mỗi 5 giây vào file trên PV
    - |
      while true; do
        echo "$(date -u +%Y-%m-%dT%H:%M:%SZ) hello from writer" >> /data/log.txt;
        sleep 5;
      done
    volumeMounts:                    # mount PVC vào đường dẫn trong container
    - name: data-vol                 # tham chiếu volume bên dưới
      mountPath: /data               # thư mục trong container
  volumes:                           # khai báo các volume
  - name: data-vol                   # tên volume (sẽ dùng trong volumeMounts)
    persistentVolumeClaim:
      claimName: app-data            # tên PVC đã tạo
```

Apply:

```bash
kubectl apply -f pod.yaml
# pod/writer created

kubectl get pvc
# NAME       STATUS   VOLUME             CAPACITY   ACCESS MODES   STORAGECLASS   AGE
# app-data   Bound    pvc-abc-def-...    1Gi        RWO            local-path     30s
```

PVC đã Bound → PV được tự tạo và bind.

```bash
kubectl exec writer -- tail -3 /data/log.txt
# 2026-12-13T08:31:10Z hello from writer
# 2026-12-13T08:31:15Z hello from writer
# 2026-12-13T08:31:20Z hello from writer
```

## 🗑 Reclaim policy — xoá PVC xong thì PV làm gì?

**🎬 Scenario — "Dev dọn PVC test, xoá luôn PV prod"**

**WHO**: Junior DevOps tuần đầu  
**WHAT**: Chạy script dọn môi trường staging: `kubectl delete pvc --all -n staging`  
**WHEN**: Sáng thứ Hai 9h, trước standup

Script được viết "dọn staging". Nhưng junior quên `-n staging` → lệnh chạy ở context `default` namespace (nơi prod data đang live). `kubectl delete pvc --all` xoá hết PVC trong `default`. Vì StorageClass default `reclaimPolicy: Delete` → mọi PV + EBS volume bị terminate luôn. Postgres prod PVC = EBS 500GB → xoá trong 5 giây. 2 tuần dữ liệu khách hàng mất. Phải restore từ snapshot RDS (may mắn có snapshot daily — chỉ mất 24h gần nhất).

Bài học rõ: `kubectl` default namespace là bẫy; `reclaimPolicy: Delete` là bẫy thứ hai; **không có backup = không có hệ thống**.



Đây là chỗ **data mất oan** nhiều nhất. Mỗi PV có `persistentVolumeReclaimPolicy`:

| Policy | Khi PVC xoá | Khi nào dùng |
|---|---|---|
| `Delete` (default) | PV **xoá luôn**, storage thật (EBS, disk) **xoá luôn**. Data **mất**. | Dev, test, data tạm |
| `Retain` | PV giữ lại ở trạng thái `Released`. Data còn trong storage. Admin dọn tay. | Prod — mọi thứ quan trọng |
| `Recycle` (deprecated) | PV wipe data, trả lại pool để PVC khác dùng. Không còn hỗ trợ. | Không dùng |

> [!CAUTION]
> **Default reclaim policy của hầu hết StorageClass là `Delete`.** Đây là bẫy. `kubectl delete pvc postgres-data` → PV xoá → EBS volume terminate → **data prod mất vĩnh viễn trong 5 giây**. Không undo. Không backup trong thao tác này.
>
> Rule: **Cho data prod, luôn luôn tạo StorageClass riêng với `reclaimPolicy: Retain`**, hoặc patch PV sau khi tạo để đổi sang Retain. **Snapshot định kỳ** là lớp bảo vệ bổ sung.

Đổi reclaim policy:

```bash
PV=$(kubectl get pvc app-data -o jsonpath='{.spec.volumeName}')
kubectl patch pv $PV -p '{"spec":{"persistentVolumeReclaimPolicy":"Retain"}}'
# persistentvolume/pvc-abc-def patched
```

## 🧠 StatefulSet — ngắn gọn

Deployment tạo Pod **interchangeable** (tên random, có thể xoá bất kỳ). Nhưng DB không hoạt động vậy — PostgreSQL master cần tên ổn định (`postgres-0`), replica (`postgres-1`, `postgres-2`) cần biết master ở đâu.

**StatefulSet** = workload controller cho stateful:
- Pod có tên theo chỉ số: `myset-0`, `myset-1`, `myset-2` (ổn định).
- Mỗi Pod có **PVC riêng** tự tạo theo template (`volumeClaimTemplates`) → `myset-data-0`, `myset-data-1`, …
- Start/stop theo thứ tự (`0` trước `1` trước `2`).
- Mỗi Pod có DNS record riêng: `myset-0.myset.default.svc.cluster.local`.

Ví dụ ngắn:

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres
spec:
  serviceName: postgres              # Headless Service để DNS cho mỗi Pod
  replicas: 3
  selector:
    matchLabels: {app: postgres}
  template:
    metadata:
      labels: {app: postgres}
    spec:
      containers:
      - name: pg
        image: postgres:16
        volumeMounts:
        - name: data
          mountPath: /var/lib/postgresql/data
  volumeClaimTemplates:              # mỗi replica tự tạo 1 PVC
  - metadata:
      name: data
    spec:
      accessModes: [ReadWriteOnce]
      resources:
        requests:
          storage: 10Gi
```

StatefulSet là chủ đề riêng (xem [Kubernetes.io docs](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/)). Trong lab dưới ta dùng Deployment + PVC đơn giản.

## 🧪 Lab chaos — "Viết → xoá Pod → còn; xoá PVC → mất; thử Retain → giữ"

Bối cảnh: Bạn QA app `uploader` upload file vào folder `/data`. Cần đảm bảo: Pod chết → file còn; Pod rescheduled → file còn; nhưng cần hiểu rõ **khi nào** data thực sự mất.

### Setup

```bash
mkdir -p ~/k8s-lab-06 && cd ~/k8s-lab-06
kubectl create namespace lab06
kubectl config set-context --current --namespace=lab06

# check storage class có sẵn
kubectl get sc
# NAME                   PROVISIONER             RECLAIMPOLICY   VOLUMEBINDINGMODE      AGE
# local-path (default)   rancher.io/local-path   Delete          WaitForFirstConsumer   10d
```

Note reclaim policy default là `Delete` — ta sẽ gãy ở Act 3.

### Act 1 — PVC + Pod, viết file, xoá Pod → file CÒN

Tạo `pvc.yaml`:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: app-data
spec:
  accessModes: [ReadWriteOnce]
  resources:
    requests:
      storage: 1Gi
  storageClassName: local-path
```

Và `writer-pod.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: writer-1
spec:
  containers:
  - name: writer
    image: alpine:3.19
    command: ["sh", "-c"]
    args:
    - |
      echo "generation=1 pod=writer-1 time=$(date -u +%FT%TZ)" >> /data/history.txt
      sleep 3600
    volumeMounts:
    - name: data
      mountPath: /data
  volumes:
  - name: data
    persistentVolumeClaim:
      claimName: app-data
```

Apply:

```bash
kubectl apply -f pvc.yaml -f writer-pod.yaml
# persistentvolumeclaim/app-data created
# pod/writer-1 created

kubectl get pvc
# NAME       STATUS   VOLUME        CAPACITY   ACCESS MODES   AGE
# app-data   Bound    pvc-xxxxxxxx  1Gi        RWO            15s
```

Đọc file:

```bash
kubectl exec writer-1 -- cat /data/history.txt
# generation=1 pod=writer-1 time=2026-12-13T08:40:00Z
```

Giờ **xoá Pod**, tạo lại:

```bash
kubectl delete pod writer-1
# pod "writer-1" deleted

kubectl get pvc
# NAME       STATUS   VOLUME        CAPACITY   ACCESS MODES   AGE
# app-data   Bound    pvc-xxxxxxxx  1Gi        RWO            2m    ← PVC còn (và PV còn)
```

Tạo `writer-2.yaml` (giống hệt nhưng tên `writer-2` và generation=2):

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: writer-2
spec:
  containers:
  - name: writer
    image: alpine:3.19
    command: ["sh", "-c"]
    args:
    - |
      echo "generation=2 pod=writer-2 time=$(date -u +%FT%TZ)" >> /data/history.txt
      sleep 3600
    volumeMounts:
    - name: data
      mountPath: /data
  volumes:
  - name: data
    persistentVolumeClaim:
      claimName: app-data
```

```bash
kubectl apply -f writer-2.yaml
kubectl exec writer-2 -- cat /data/history.txt
# generation=1 pod=writer-1 time=2026-12-13T08:40:00Z    ← dòng cũ CÒN
# generation=2 pod=writer-2 time=2026-12-13T08:42:30Z    ← dòng mới append
```

**Pod chết, data sống**. Khác hẳn Pod không có PVC.

### Act 2 — Xoá PVC với reclaim policy `Delete` → data MẤT

Đây là bẫy. StorageClass default có `reclaimPolicy: Delete` → xoá PVC = PV bị xoá = data bay.

```bash
kubectl delete pod writer-2
kubectl delete pvc app-data
# persistentvolumeclaim "app-data" deleted

kubectl get pv
# (không có PV nào — đã auto delete)
```

🚑 **Cứu hỏa moment**: Data trong `/data/history.txt` **mất vĩnh viễn**. Trên OrbStack, thư mục `/var/lib/rancher/k3s/storage/pvc-xxxxxxxx` cũng đã bị xoá bởi provisioner.

Tạo lại PVC + Pod:

```bash
kubectl apply -f pvc.yaml -f writer-2.yaml
kubectl exec writer-2 -- cat /data/history.txt
# generation=2 pod=writer-2 time=2026-12-13T08:50:00Z    ← chỉ dòng MỚI, lịch sử không còn
```

**Bài học Act 2**: Xoá PVC = xoá data (với `Delete` policy). Không có undo. Trong prod, thao tác `kubectl delete pvc` phải cực kỳ cẩn thận.

### Act 3 — Tạo StorageClass với `Retain`, giữ data qua xoá PVC

Tạo SC mới với reclaim policy an toàn. File `sc-retain.yaml`:

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: local-path-retain            # tên SC mới
provisioner: rancher.io/local-path   # dùng cùng provisioner OrbStack
reclaimPolicy: Retain                # khác default: giữ PV khi PVC xoá
volumeBindingMode: WaitForFirstConsumer
```

```bash
kubectl apply -f sc-retain.yaml
# storageclass.storage.k8s.io/local-path-retain created
```

Tạo PVC mới dùng SC này. `pvc-retain.yaml`:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: app-data-retain
spec:
  accessModes: [ReadWriteOnce]
  resources:
    requests:
      storage: 1Gi
  storageClassName: local-path-retain   # <-- SC mới
```

Và Pod `writer-retain.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: writer-retain
spec:
  containers:
  - name: writer
    image: alpine:3.19
    command: ["sh", "-c"]
    args:
    - |
      echo "generation=retain time=$(date -u +%FT%TZ)" >> /data/history.txt
      sleep 3600
    volumeMounts:
    - name: data
      mountPath: /data
  volumes:
  - name: data
    persistentVolumeClaim:
      claimName: app-data-retain
```

```bash
kubectl apply -f pvc-retain.yaml -f writer-retain.yaml
kubectl exec writer-retain -- cat /data/history.txt
# generation=retain time=2026-12-13T08:55:00Z

# note tên PV để verify sau:
PV=$(kubectl get pvc app-data-retain -o jsonpath='{.spec.volumeName}')
echo "PV: $PV"
# PV: pvc-abcd-1234-...
```

Giờ xoá Pod + PVC — theo kiểu Act 2:

```bash
kubectl delete pod writer-retain
kubectl delete pvc app-data-retain
# persistentvolumeclaim "app-data-retain" deleted

kubectl get pv
# NAME                    CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS      CLAIM
# pvc-abcd-1234-...       1Gi        RWO            Retain           Released    lab06/app-data-retain
```

PV **còn** với status `Released` (có người đã thuê, giờ trả nhưng chưa dọn). Data vẫn còn trong storage.

**Reclaim** (gắn lại PV vào PVC mới) không trivial — phải manually clear `claimRef` trong PV:

```bash
kubectl patch pv $PV -p '{"spec":{"claimRef":null}}'
# persistentvolume/pvc-abcd-1234-... patched

kubectl get pv $PV
# STATUS: Available                  ← sẵn sàng được claim lại
```

Giờ tạo PVC mới với **cùng tên** để nó bind lại PV đó (vì SC + size match + Available):

```bash
kubectl apply -f pvc-retain.yaml
kubectl get pvc
# NAME              STATUS   VOLUME                  CAPACITY   AGE
# app-data-retain   Bound    pvc-abcd-1234-...       1Gi        10s   ← bind lại cùng PV
```

> [!NOTE]
> Hành vi thực tế: với `WaitForFirstConsumer`, PVC Pending cho đến khi Pod schedule. Nếu muốn ép bind vào PV cụ thể, dùng field `spec.volumeName: pvc-abcd-...` trong PVC.

Apply lại Pod, verify data còn:

```bash
kubectl apply -f writer-retain.yaml
kubectl exec writer-retain -- cat /data/history.txt
# generation=retain time=2026-12-13T08:55:00Z            ← dòng CŨ còn
```

**Bài học Act 3**: `Retain` policy giữ data khi PVC xoá — admin có thể reclaim. Phức tạp hơn nhưng an toàn cho prod.

### Act 4 — "2 Pod cùng mount RWO PVC → 1 Pod Pending với MultiAttachError"

RWO = 1 node. Nếu 2 Pod cùng node → OK. Nếu cross-node → Pod 2 kẹt.

Tạo 2 Pod cùng mount `app-data-retain`. File `two-pods.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: writer-a
spec:
  containers:
  - {name: w, image: alpine:3.19, command: ["sh","-c","sleep 3600"], volumeMounts: [{name: d, mountPath: /data}]}
  volumes:
  - name: d
    persistentVolumeClaim: {claimName: app-data-retain}
---
apiVersion: v1
kind: Pod
metadata:
  name: writer-b
spec:
  containers:
  - {name: w, image: alpine:3.19, command: ["sh","-c","sleep 3600"], volumeMounts: [{name: d, mountPath: /data}]}
  volumes:
  - name: d
    persistentVolumeClaim: {claimName: app-data-retain}
```

Trên OrbStack chỉ có 1 node → cả 2 Pod sẽ schedule cùng node → **không trigger MultiAttachError**. Nhưng vẫn có thể gãy do CSI driver không cho concurrent mount. Thử:

```bash
# xoá writer-retain trước nếu còn
kubectl delete pod writer-retain --ignore-not-found

kubectl apply -f two-pods.yaml
kubectl get pods
# Trường hợp 1 (OrbStack, cùng node): cả 2 Running sau vài giây
# Trường hợp 2 (multi-node EKS, 2 Pod khác node): 1 Pod Pending

kubectl describe pod writer-b | tail -20
# ... (nếu Pending, sẽ thấy)
# Warning  FailedAttachVolume   ...  Multi-Attach error for volume "pvc-xxx"
#                                    Volume is already exclusively attached to one node
```

🚑 **Cứu hỏa moment** (nếu Pending): RWO đã bị "bắt" bởi Pod kia. Fix:

**Option A**: Chuyển sang RWX (nhưng cần storage backend hỗ trợ — EFS, NFS, Azure File). Trên OrbStack `local-path` không hỗ trợ RWX.

**Option B**: Dùng 2 PVC riêng (nếu app không cần share storage).

**Option C**: Chấp nhận chỉ 1 replica cho stateful workload — dùng StatefulSet 1 replica, hoặc Deployment với `strategy: Recreate` (không rolling, dừng cũ trước mới).

Trên OrbStack 1 node, cả 2 Pod cùng mount OK nhưng **cùng ghi vào file có thể corrupt**. Đó là lý do RWO exist — K8s cố chặn bạn.

Clean:

```bash
kubectl delete -f two-pods.yaml
```

### Act 5 — "WaitForFirstConsumer" — PVC pending là bình thường

Thử tạo PVC riêng, không Pod. Verify PVC pending không panic.

```yaml
# pvc-standalone.yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata: {name: lonely-pvc}
spec:
  accessModes: [ReadWriteOnce]
  resources: {requests: {storage: 1Gi}}
  storageClassName: local-path
```

```bash
kubectl apply -f pvc-standalone.yaml
kubectl get pvc lonely-pvc
# NAME         STATUS    VOLUME   CAPACITY   ACCESS MODES   STORAGECLASS   AGE
# lonely-pvc   Pending                                      local-path     10s

kubectl describe pvc lonely-pvc | tail -10
# ...
# Events:
#   Type    Reason                Message
#   Normal  WaitForFirstConsumer  waiting for first consumer to be created before binding
```

**Bài học**: `WaitForFirstConsumer` → PVC đợi Pod schedule rồi mới trigger tạo PV. Pending là bình thường, KHÔNG phải lỗi. Trong `Immediate` mode (cài trong SC), PV tạo ngay — ít optimal cho multi-AZ.

```bash
kubectl delete pvc lonely-pvc
```

### Act 6 — Dọn

```bash
kubectl delete namespace lab06
# hết Pod, PVC bên trong

# PV `Retain` mà bạn đã tạo (nếu còn Released, data còn) phải xoá tay:
kubectl get pv | grep local-path-retain
kubectl delete pv <tên-pv-retain>    # tùy chọn
kubectl delete storageclass local-path-retain
```

### Tóm tắt lab

| Act | Việc | Bài học |
| :---: | --- | --- |
| 1 | PVC + Pod, xoá Pod, file còn | Data trong PVC sống qua Pod chết |
| 2 | Xoá PVC với `Delete` policy → data mất | `Delete` là default nguy hiểm |
| 3 | SC mới `Retain`, xoá PVC → PV `Released`, data còn | `Retain` an toàn prod; cần reclaim tay |
| 4 | 2 Pod cùng RWO PVC → MultiAttachError (multi-node) | RWO = 1 node; cần RWX cho multi-pod cross-node |
| 5 | PVC standalone Pending với `WaitForFirstConsumer` | Pending không phải lỗi, đợi Pod trigger |

## 📋 Bảng cheat — scenario → chọn gì

| Scenario | StorageClass | Access mode | Reclaim |
|---|---|---|---|
| Dev/test, không cần giữ data | `local-path` (OrbStack) | RWO | Delete |
| Prod single-pod stateful (Postgres single master) | EBS/Disk SC riêng | RWO | **Retain** + snapshot |
| Prod multi-pod cần share data (upload folder cho nhiều backend Pod) | EFS/NFS SC | RWX | Retain |
| Cache tạm, chia sẻ giữa containers trong 1 Pod | — | — | `emptyDir` (không dùng PVC) |
| Monitoring agent đọc log node | — | — | `hostPath` (không dùng PVC) |
| Postgres cluster 3 replica | SC prod | RWO (mỗi replica 1 PVC) | **Retain** |

## ✅ Check — sẵn sàng cho Module 07?

- [ ] Giải thích được **vì sao** Volume Docker không đủ cho multi-node K8s — bằng analogy "tủ phòng trọ" vs "kho thành phố".
- [ ] Phân biệt được **PV** (resource cluster) và **PVC** (request namespace-level, Pod reference).
- [ ] Biết **StorageClass** là template để tự provision PV dynamic.
- [ ] Nhớ 3 access mode chính: RWO, ROX, RWX — và RWO là **1 node**, không phải 1 Pod.
- [ ] Nhớ `Delete` vs `Retain` reclaim policy — và vì sao `Retain` an toàn prod.
- [ ] Viết được YAML PVC + Pod reference PVC qua `spec.volumes[].persistentVolumeClaim.claimName`.
- [ ] Biết `kubectl describe pvc` để debug (Pending = WaitForFirstConsumer là normal).
- [ ] Hiểu `StatefulSet` là gì, vì sao DB thường dùng nó thay vì Deployment.

## 📚 Đọc thêm

- [Kubernetes.io — Persistent Volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/) — doc chính thức.
- [Kubernetes.io — Storage Classes](https://kubernetes.io/docs/concepts/storage/storage-classes/) — danh sách provisioners.
- [Kubernetes.io — StatefulSet](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/) — khi nào không dùng Deployment.
- [CSI drivers — danh sách](https://kubernetes-csi.github.io/docs/drivers.html) — hệ sinh thái storage provider.
- [AWS EBS CSI driver](https://github.com/kubernetes-sigs/aws-ebs-csi-driver) — nếu deploy lên EKS.
- Blog: *"Kubernetes Storage: Beyond PVCs"* — pattern snapshot, backup, DR cho data K8s.

---

**Tiếp theo:** [Module 07 — Ingress](07-ingress.vi.md)
