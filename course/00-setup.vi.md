# 0. Setup — Bật Kubernetes trong OrbStack

**Mục tiêu:** Có một **cluster Kubernetes** chạy trên Mac. Cài `kubectl`. Chạy Pod đầu tiên (`hello-world`-equivalent) để xác nhận cluster hoạt động. Hiểu khác biệt giữa `docker` (bạn đã quen) và `kubectl` (bạn sắp quen).

## 🤔 Các từ cần biết trước

| Từ | Nghĩa (plain language) |
| --- | --- |
| **Kubernetes** (viết tắt K8s) | Phần mềm quản lý nhiều container trên nhiều máy. "Orchestration". |
| **Cluster** | Tập hợp máy (node) chạy K8s cùng nhau, hoạt động như 1 hệ thống lớn. |
| **Node** | Một máy trong cluster (có thể là máy ảo). Mac bạn = 1 cluster có 1 node. |
| **Control plane** | "Não" của cluster — nhận lệnh, lên lịch, theo dõi. |
| **Worker** | Node chạy container thật. Trên OrbStack, control plane + worker cùng chung. |
| **Pod** | Đơn vị nhỏ nhất K8s chạy. Chứa 1 (hoặc vài) container. Chi tiết [Module 02](02-pod-dau-tien.vi.md). |
| **kubectl** | Command line tool để nói chuyện với cluster. Giống `docker` của Docker. |
| **Context** | Cấu hình `kubectl` chỉ cluster nào đang dùng. Giống Docker context. |
| **Namespace** | "Thư mục" logic trong cluster để nhóm resource. Mặc định `default`. |
| **Manifest** | File YAML mô tả resource K8s (Pod, Service…). `kubectl` áp dụng manifest. |

## 🧠 Trước khi cài — hiểu K8s **khác** gì Docker

Bạn đã quen `docker run nginx` → container chạy. Giờ `kubectl run nginx` → cũng container chạy, nhưng **phức tạp hơn nhiều** bên dưới. Vì sao phức tạp?

> [!IMPORTANT]
> **Analogy — Xưởng 1 thợ vs nhà máy 100 thợ**
>
> **Docker**: bạn đứng ngay cạnh thợ, chỉ tay "làm cái này", thợ làm ngay. Nhanh, trực tiếp, dễ hiểu.
>
> **Kubernetes**: nhà máy có 100 thợ ở 10 phân xưởng. Bạn **đưa order cho giám đốc**, giám đốc:
> - Chọn phân xưởng rảnh nhất (scheduler)
> - Giao cho 3 thợ làm song song cho nhanh (replica)
> - Nếu 1 thợ nghỉ, giám đốc tự thuê thợ khác thay (self-healing)
> - Nếu order tăng, giám đốc tự thuê thêm thợ (auto-scaling)
> - Giám đốc viết nhật ký ai làm gì (audit log)
>
> Bạn **không bao giờ ra lệnh thẳng cho thợ** — luôn qua giám đốc. Đó là **control plane**.

Mental model cốt lõi: trong K8s, bạn **tuyên bố mong muốn** ("tôi muốn 3 bản nginx chạy"), control plane **tự lo cách đạt**. Khác Docker nơi bạn **ra lệnh trực tiếp** ("chạy container này ngay").

**Declarative** (K8s) vs **Imperative** (Docker) — tạm dịch "khai báo" vs "ra lệnh". Ghi nhớ từ này; sẽ gặp hoài.

```mermaid
flowchart LR
    You[Bạn] -->|docker run| Daemon[Docker daemon]
    Daemon --> C1[Container chạy ngay]

    You2[Bạn] -->|kubectl apply| API[K8s API server]
    API --> ETCD[(etcd<br/>lưu trạng thái<br/>mong muốn)]
    ETCD -.-> Ctrl[Controller<br/>so sánh thực tế vs mong muốn]
    Ctrl -->|chênh lệch| Sched[Scheduler]
    Sched -->|chỉ định node| Kubelet[Kubelet trên node]
    Kubelet --> C2[Container chạy]

    style Daemon fill:#d4edda,stroke:#155724,color:#000
    style API fill:#d1ecf1,stroke:#0c5460,color:#000
    style ETCD fill:#fff3cd,stroke:#856404,color:#000
    style Ctrl fill:#d1ecf1,stroke:#0c5460,color:#000
    style Sched fill:#d1ecf1,stroke:#0c5460,color:#000
    style Kubelet fill:#d1ecf1,stroke:#0c5460,color:#000
```

Bên trái 1 đường thẳng. Bên phải nhiều component qua lại. Đổi lại được gì? **Tự healing, scale, update không downtime, multi-node** — là phần Phase 1 sẽ dạy.

## 📥 Bật K8s trong OrbStack

OrbStack có **K8s built-in** — bạn không cần cài Minikube, kind, Docker Desktop.

### Bước 1 — Enable K8s mode

1. Mở OrbStack
2. Settings → **Kubernetes** → bật toggle "Enable Kubernetes"
3. OrbStack sẽ tải K8s binaries (lần đầu mất ~1 phút)
4. Chờ status "Kubernetes: Running"

> [!NOTE]
> **Tại sao OrbStack?** Vì bạn đã có nó từ docker-lab. OrbStack K8s dùng **k3s** (K8s nhẹ) chạy trong VM Linux của OrbStack. Có thể dùng Minikube, kind, Docker Desktop — nhưng OrbStack tích hợp sẵn `kubectl` + `kubeconfig`.

### Bước 2 — Verify `kubectl`

Mở Terminal:

```bash
kubectl version
# Client Version: v1.31.x
# Server Version: v1.31.x
```

Giải thích:
- `Client Version` = phiên bản `kubectl` (chương trình trên Mac).
- `Server Version` = phiên bản K8s trong cluster. Hai bên chênh lệch nhỏ (1-2 minor version) là bình thường.

Nếu báo `command not found: kubectl`:
- Mở OrbStack → Settings → Kubernetes → phải có "kubectl" trong PATH. Nếu không: `brew install kubectl` hoặc download từ `kubernetes.io/releases/download/`.

Nếu báo `The connection to the server ... was refused`:
- K8s chưa start. Check OrbStack Settings → Kubernetes → "Running".

### Bước 3 — Xem context

Giống Docker, `kubectl` có **context** chỉ cluster nào đang dùng:

```bash
kubectl config get-contexts
# CURRENT   NAME        CLUSTER     AUTHINFO    NAMESPACE
# *         orbstack    orbstack    orbstack
```

Dấu `*` ở `orbstack` = đang dùng cluster OrbStack. Nếu sau này bạn có cluster production (EKS, GKE), sẽ có nhiều context. Chuyển:

```bash
kubectl config use-context orbstack
```

### Bước 4 — Xem node

```bash
kubectl get nodes
# NAME       STATUS   ROLES                  AGE   VERSION
# orbstack   Ready    control-plane,master   1m    v1.31.x
```

Giải thích:
- **1 node** tên `orbstack` — vì máy Mac bạn = 1 cluster có 1 node.
- **Roles** = `control-plane,master` — node này vừa là "giám đốc" (control plane) vừa là "thợ" (worker). Trong cluster prod, 2 role này tách ra.
- **STATUS Ready** = node sẵn sàng nhận Pod.

> [!TIP]
> Khi học, **1 node là đủ**. Khi thực sự cần multi-node để test (Pod bị scheduled sao, affinity rule…), dùng `kind` để tạo cluster 3 node ảo trên Mac.

### Bước 5 — Chạy Pod đầu tiên

```bash
kubectl run my-first-pod --image=nginx:alpine
# pod/my-first-pod created
```

Giải thích từng chữ:
- `kubectl run` = tạo Pod. Giống `docker run` nhưng khác — chi tiết Module 02.
- `my-first-pod` = tên Pod bạn đặt.
- `--image=nginx:alpine` = image để chạy (giống Docker).

Verify:

```bash
kubectl get pods
# NAME           READY   STATUS    RESTARTS   AGE
# my-first-pod   1/1     Running   0          5s
```

- `READY 1/1` = 1/1 container trong Pod đã ready.
- `STATUS Running` = Pod đang chạy.
- `RESTARTS 0` = chưa crash lần nào.

Xem log:

```bash
kubectl logs my-first-pod
# ... (log nginx bình thường)
```

Vào Pod (giống `docker exec`):

```bash
kubectl exec -it my-first-pod -- sh
# / #
```

Giải thích:
- `-it` = interactive terminal. Giống Docker.
- `-- sh` = chạy `sh` bên trong Pod. Dấu `--` tách lệnh của `kubectl` và lệnh trong container.

Trong Pod, thử:
```sh
/ # curl -s localhost:80 | head -5
```

Thấy HTML nginx. Container hoạt động. Thoát:
```sh
/ # exit
```

### Bước 6 — Dọn

```bash
kubectl delete pod my-first-pod
# pod "my-first-pod" deleted
```

Giải thích: `kubectl delete` vs `docker rm` — `delete` **không cần stop trước**. K8s tự stop rồi delete.

## 🔄 `kubectl` vs `docker` — bảng đối chiếu

| Việc | Docker | kubectl |
|---|---|---|
| Chạy container | `docker run nginx` | `kubectl run nginx --image=nginx` |
| Liệt kê | `docker ps` | `kubectl get pods` |
| Logs | `docker logs <name>` | `kubectl logs <name>` |
| Exec shell | `docker exec -it <name> sh` | `kubectl exec -it <name> -- sh` |
| Xoá | `docker rm <name>` | `kubectl delete pod <name>` |
| Inspect | `docker inspect <name>` | `kubectl describe pod <name>` |
| Chạy ad-hoc | `docker run --rm -it alpine sh` | `kubectl run -it --rm debug --image=alpine -- sh` |

> [!NOTE]
> **Khác biệt chính**: trong K8s bạn hiếm khi dùng `kubectl run`. Thực tế, bạn viết **YAML manifest** rồi `kubectl apply -f manifest.yaml`. `kubectl run` chỉ dùng cho quick test. Module 02 sẽ chuyển sang style YAML.

## 🚑 Troubleshoot: setup lỗi thường gặp

### Lỗi A — `connection refused` khi gõ `kubectl`

**Triệu chứng**:
```
The connection to the server localhost:6443 was refused
```

**Nguyên nhân**: K8s chưa chạy, hoặc context sai.

**Fix**:
```bash
# Check OrbStack K8s status
kubectl config current-context
# Phải in "orbstack". Nếu khác (ví dụ "docker-desktop" từ cũ):
kubectl config use-context orbstack
```

Nếu context đúng mà vẫn lỗi: mở OrbStack, Settings → Kubernetes → tắt rồi bật lại.

### Lỗi B — `kubectl` chậm, mất 10 giây mới ra kết quả

**Nguyên nhân**: context đang trỏ tới cluster xa (ví dụ cũ trong `~/.kube/config`) nhưng cluster đó không tồn tại nữa, `kubectl` phải chờ timeout.

**Fix**:
```bash
kubectl config get-contexts         # xem danh sách context
kubectl config delete-context old-context-name   # xoá context cũ chết
kubectl config use-context orbstack
```

### Lỗi C — Pod stuck ở `Pending` mãi

**Triệu chứng**:
```bash
kubectl get pods
# NAME       STATUS    AGE
# my-pod     Pending   2m
```

**Chẩn đoán**:
```bash
kubectl describe pod my-pod
# ... Events: (cuối output)
# FailedScheduling: 0/1 nodes are available: 1 node(s) didn't match Pod affinity/anti-affinity rules
# HOẶC: Insufficient cpu
```

**Nguyên nhân phổ biến**: node hết CPU/RAM, hoặc Pod yêu cầu resource cluster không đáp ứng.

**Fix**: xem events chi tiết, giảm resource request, hoặc tăng RAM cấp cho OrbStack.

## ✅ Check — sẵn sàng cho Module 01?

- [ ] `kubectl version` in Client + Server version.
- [ ] `kubectl get nodes` thấy 1 node `Ready`.
- [ ] `kubectl run` + `kubectl get pods` + `kubectl delete pod` chạy được chu trình đủ.
- [ ] Bạn giải thích được (lời thường) khác biệt **Declarative** (K8s) vs **Imperative** (Docker).
- [ ] Bạn hiểu **control plane** vs **worker node** (dù trên Mac là cùng 1 máy).

4 dòng đầu PASS = cluster sẵn sàng. 2 dòng cuối PASS = tư duy sẵn sàng.

## 📚 Đọc thêm

- [OrbStack Docs — Kubernetes](https://docs.orbstack.dev/kubernetes/) — chính thức.
- [Kubernetes.io — Basics tutorial](https://kubernetes.io/docs/tutorials/kubernetes-basics/) — browser-based, không cần cài.
- [kubectl cheat sheet](https://kubernetes.io/docs/reference/kubectl/cheatsheet/) — reference chính thức.

---

**Tiếp theo:** [Module 01 — Kubernetes là gì và vì sao cần](01-k8s-la-gi.vi.md)
