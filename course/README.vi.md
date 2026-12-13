# K8s Lab — Course cho người đã biết Docker

Course này **tiếp nối** [docker-lab](https://github.com/nguyentrongoanh/docker-lab). Bạn nên hoàn thành ít nhất **Phase 1 của docker-lab** (module 00-12) trước khi vào đây — course này giả định bạn đã biết container, image, Compose, bind mount, network bridge, log reading.

## 🎯 Course này đưa bạn tới đâu

Sau 12 module, bạn:
- **Giải thích được** vì sao Compose "đủ cho dev" nhưng không đủ cho prod — và Kubernetes giải quyết vấn đề gì
- **Deploy** một app lên cluster, scale lên 5 replica, update version không mất request
- **Đọc hiểu** 95% YAML team viết: Deployment, Service, Ingress, ConfigMap, Secret, HPA
- **Debug** Pod CrashLoopBackOff, Service không có endpoint, Ingress 404 — theo bằng chứng, không đoán
- **Dùng** Helm chart có sẵn, viết chart đơn giản
- **Sẵn sàng thi CKAD** (Certified Kubernetes Application Developer) — nếu muốn chứng chỉ

Nếu học nghiêm túc (10-15h/tuần): ~3 tháng. Mỗi module 90-120 phút.

## 🧰 Cần có trước khi bắt đầu

- macOS + **OrbStack** (OrbStack có K8s mode — không cần Docker Desktop hay Minikube)
- Hoàn thành [docker-lab Phase 1](https://github.com/nguyentrongoanh/docker-lab) (module 00-12)
- Hoặc tương đương: biết `docker run`, `docker compose`, bind mount, network bridge
- Trình duyệt web, Terminal quen

> [!NOTE]
> Course dùng OrbStack để tiện cho reader docker-lab. Trên Linux: dùng `kind` hoặc `k3d`. Trên Windows: WSL2 + kind. Lệnh `kubectl` giống nhau mọi OS.

## 🗺 Lộ trình

**14 module** chia làm 2 Phase:

### Phase 1 — Kubernetes Fundamentals (module 00-09)

| # | Module | Nội dung |
|:---:|---|---|
| 00 | [Setup cluster](00-setup.vi.md) | Bật K8s trong OrbStack, `kubectl` đầu tiên |
| 01 | [K8s là gì](01-k8s-la-gi.vi.md) | Vì sao Compose không đủ, K8s giải quyết gì |
| 02 | [Pod đầu tiên](02-pod-dau-tien.vi.md) | Pod = container + metadata, lifecycle, logs, exec, init container |
| 03 | [Deployment](03-deployment.vi.md) | Self-heal, scale, rolling update, rollback, ReplicaSet hierarchy |
| 04 | [Service & DNS](04-service-va-dns.vi.md) | ClusterIP, NodePort, LoadBalancer, Headless, DNS CoreDNS |
| 05 | [ConfigMap & Secret](05-configmap-va-secret.vi.md) | Config tách code, 3 cách consume, Sealed Secrets, pitfall rollout |
| 06 | [Volume & PVC](06-volume-va-pvc.vi.md) | PV, PVC, StorageClass, access mode, reclaim policy, StatefulSet |
| 07 | [Ingress](07-ingress.vi.md) | HTTP route, host/path, TLS, cert-manager, nginx-ingress install |
| 08 | [Probe](08-probe.vi.md) | Liveness vs Readiness vs Startup, graceful shutdown, preStop |
| 09 | [Debug Pod](09-debug-pod.vi.md) | 5 Pod state + debug framework, `kubectl debug` ephemeral container |

### Phase 2 — Ecosystem (module 10-12)

| # | Module | Nội dung |
|:---:|---|---|
| 10 | [Helm](10-helm.vi.md) | Chart, Release, Repository, template, rollback, atomic install |
| 11 | [RBAC & ServiceAccount](11-rbac-va-serviceaccount.vi.md) | Role/ClusterRole/Binding, can-i, in-cluster API, external OIDC |
| 12 | [HPA & Job/CronJob](12-hpa-va-job.vi.md) | Auto-scale (metrics-server), batch Job, CronJob + TZ gotcha |
| – | [Cheat sheet](cheat-sheet.vi.md) | `kubectl` reference nhanh, decision tree debug, safety table |

Sau course này: nếu muốn tiếp, chuyển sang [platform-lab](https://github.com/nguyentrongoanh/platform-lab) (chưa viết) — GitOps, service mesh, observability.

## 🧪 Lab chaos

Giống docker-lab: cuối mỗi module (từ 02 trở đi) có Lab chaos 3-6 Act mô phỏng sự cố thật (Pod CrashLoop giữa đêm, Ingress 502 vào giờ cao điểm, rolling update kẹt, config lỡ commit secret). Đây là chỗ bạn thấm kiến thức, hơn xa demo sạch.

## 📂 Reference apps

Course dùng vài app nhỏ để minh hoạ, không clone trước:

- **nginx** — app hello world
- **podinfo** ([stefanprodan/podinfo](https://github.com/stefanprodan/podinfo)) — microservice có metrics, health, config reload — chuẩn K8s demo
- **podtato-head** — K8s canonical demo app
- **FastAPI stack** từ docker-lab module 09 — deploy lên K8s ở module 03-04

## 🆘 Bị mắc kẹt

- `kubectl` báo lỗi lạ → copy nguyên dòng, dán Google. K8s community lớn.
- Cluster không lên → quay lại [Module 00](00-setup.vi.md), reset OrbStack K8s.
- Lab chaos rối → reset namespace: `kubectl delete namespace lab && kubectl create namespace lab`.

---

**Bắt đầu:** [Module 00 — Setup cluster](00-setup.vi.md)
