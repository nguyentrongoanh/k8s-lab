# K8s Lab — Kubernetes cho người đã biết Docker

Course Kubernetes tiếng Việt, tiếp nối [docker-lab](https://github.com/nguyentrongoanh/docker-lab).

**Điều kiện tiên quyết**: đã hoàn thành ít nhất Phase 1 của docker-lab (module 00-12). Biết container, image, Compose, networking, debug Docker.

## 🎯 Mục tiêu

Sau course bạn:
- Giải thích được **tại sao cần Kubernetes** khi đã có Docker Compose
- Dựng được cluster K8s local bằng **kind** hoặc **OrbStack**
- Deploy, scale, update một app lên cluster, không mất downtime
- Debug Pod không start, Service không kết nối, Ingress không route
- Đọc hiểu YAML của team, sửa được, review được
- Sẵn sàng thi **CKAD** (Certified Kubernetes Application Developer)

## 📘 Beginner course — `course/*.vi.md`

**→ [course/README.vi.md](course/README.vi.md)** — roadmap + 12 module.

Cùng format với docker-lab: analogy đời thường, bảng "🤔 Các từ cần biết trước", scenario-first, lab chaos 3-6 Act, GitHub Alerts, Mermaid diagrams.

## 🧰 Yêu cầu

- macOS + OrbStack (OrbStack có K8s mode built-in — không cần Minikube/Docker Desktop)
- Hoặc Linux + kind/k3d
- Đã học docker-lab Phase 1

## 🗺 So sánh với docker-lab

| | docker-lab | k8s-lab (course này) |
|---|---|---|
| **Scope** | 1 máy, chạy container | Nhiều máy (cluster), orchestration |
| **Tool chính** | `docker`, `docker compose` | `kubectl`, `helm`, `kustomize` |
| **Mục tiêu** | Dev env, QA, CI đơn giản | Production deployment, scale, HA |
| **Phase** | 1 (basics) + 2 (production) | 1 (fundamentals) + 2 (ecosystem) |

## 📝 Giấy phép

Miễn phí để học và chia sẻ. Tool/framework theo license riêng.
