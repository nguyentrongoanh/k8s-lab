# Cheat Sheet — Tra cứu `kubectl` + Helm nhanh

Tra theo **việc cần làm**, không theo chữ cái lệnh. Mỗi lệnh: syntax + 1 dòng giải thích + ví dụ.

> [!TIP]
> Cách dùng: không cố nhớ hết. Gặp task → Cmd+F keyword → copy lệnh → đọc giải thích. Dùng vài lần tự nhớ.

## 📑 Mục lục

- [Verify setup](#-verify-setup)
- [Context & Namespace](#-context--namespace)
- [Pods](#-pods)
- [Deployment](#-deployment)
- [Service](#-service)
- [ConfigMap & Secret](#-configmap--secret)
- [PVC & Volume](#-pvc--volume)
- [Ingress](#-ingress)
- [Probe](#-probe)
- [Debug & Troubleshoot](#-debug--troubleshoot)
- [Helm](#-helm)
- [RBAC & ServiceAccount](#-rbac--serviceaccount)
- [HPA & Job/CronJob](#-hpa--jobcronjob)
- [Events & Logs](#-events--logs)
- [Cleanup](#-cleanup)
- [Decision tree debug](#-decision-tree-debug)
- [Bảng an toàn lệnh](#-bảng-an-toàn-lệnh)

---

## ✅ Verify setup

| Lệnh | Giải thích | Ví dụ |
| --- | --- | --- |
| `kubectl version` | Client + Server version | `kubectl version` |
| `kubectl cluster-info` | API server URL + CoreDNS | `kubectl cluster-info` |
| `kubectl get nodes` | Node trong cluster | `kubectl get nodes -o wide` |
| `kubectl api-resources` | Danh sách resource K8s hỗ trợ + shortname | `kubectl api-resources \| grep deploy` |
| `kubectl api-versions` | API version đã enable | `kubectl api-versions` |

Chi tiết: [Module 00 — Setup](00-setup.vi.md).

---

## 🧭 Context & Namespace

| Lệnh | Giải thích | Ví dụ |
| --- | --- | --- |
| `kubectl config get-contexts` | List context (cluster đã config) | `kubectl config get-contexts` |
| `kubectl config current-context` | Context hiện tại | `kubectl config current-context` |
| `kubectl config use-context <name>` | Chuyển cluster | `kubectl config use-context orbstack` |
| `kubectl get namespaces` | List namespace | `kubectl get ns` |
| `kubectl create namespace <name>` | Tạo namespace | `kubectl create ns lab10` |
| `kubectl config set-context --current --namespace=<ns>` | Đặt namespace mặc định | `kubectl config set-context --current --namespace=lab10` |
| `kubectl get pods -n <ns>` | Pod ở namespace cụ thể | `kubectl get pods -n kube-system` |
| `kubectl get pods -A` | Pod ở **all** namespace | `kubectl get pods -A` |

---

## 📦 Pods

### Tạo / xem

| Lệnh | Giải thích | Ví dụ |
| --- | --- | --- |
| `kubectl run <name> --image=<img>` | Tạo Pod nhanh (ad-hoc) | `kubectl run nginx --image=nginx` |
| `kubectl run <name> --image=<img> --rm -it -- sh` | Pod tạm, exit là xoá | `kubectl run tmp --rm -it --image=busybox -- sh` |
| `kubectl apply -f pod.yaml` | Tạo/update từ YAML (declarative) | `kubectl apply -f pod.yaml` |
| `kubectl get pods` | List Pod | `kubectl get pods` |
| `kubectl get pods -o wide` | Thêm cột NODE, IP | `kubectl get pods -o wide` |
| `kubectl get pods -l app=web` | Filter theo label | `kubectl get pods -l app=web,env=prod` |
| `kubectl get pod <name> -o yaml` | Full YAML | `kubectl get pod my-pod -o yaml` |
| `kubectl get pod <name> -o jsonpath='{.status.podIP}'` | Trích 1 field | xem IP Pod |
| `kubectl get pods --watch` | Stream thay đổi | `kubectl get pods -w` |

### Vào Pod / chạy lệnh

| Lệnh | Giải thích | Ví dụ |
| --- | --- | --- |
| `kubectl exec -it <pod> -- sh` | Shell trong Pod | `kubectl exec -it my-pod -- sh` |
| `kubectl exec <pod> -- env` | Chạy lệnh không TTY | `kubectl exec my-pod -- env \| grep DB` |
| `kubectl exec <pod> -c <container> -- sh` | Multi-container: chọn container | `kubectl exec my-pod -c sidecar -- sh` |
| `kubectl exec <pod> -- curl http://svc` | Test kết nối từ Pod | `kubectl exec my-pod -- curl -v http://backend/health` |
| `kubectl debug <pod> -it --image=nicolaka/netshoot --target=<container>` | Ephemeral debug container (modern) | `kubectl debug my-pod -it --image=nicolaka/netshoot --target=app` |
| `kubectl debug node/<node> -it --image=ubuntu` | Vào node | `kubectl debug node/orbstack -it --image=ubuntu` |

### Copy file

| Lệnh | Giải thích | Ví dụ |
| --- | --- | --- |
| `kubectl cp <pod>:<path> <local>` | Pod → local | `kubectl cp my-pod:/tmp/log.txt ./log.txt` |
| `kubectl cp <local> <pod>:<path>` | Local → Pod | `kubectl cp ./config.yml my-pod:/etc/config.yml` |

### Port forward

| Lệnh | Giải thích | Ví dụ |
| --- | --- | --- |
| `kubectl port-forward pod/<pod> <local>:<pod-port>` | Pod → localhost | `kubectl port-forward pod/my-pod 8080:80` |
| `kubectl port-forward svc/<svc> <local>:<svc-port>` | Service → localhost (preferred) | `kubectl port-forward svc/web 9898:9898` |

Chi tiết: [Module 02 — Pod](02-pod-dau-tien.vi.md), [Module 09 — Debug](09-debug-pod.vi.md).

---

## 🚀 Deployment

| Lệnh | Giải thích | Ví dụ |
| --- | --- | --- |
| `kubectl create deployment <name> --image=<img>` | Tạo nhanh | `kubectl create deployment web --image=nginx` |
| `kubectl apply -f deployment.yaml` | Từ YAML | `kubectl apply -f deploy.yaml` |
| `kubectl get deployments` | List | `kubectl get deploy` |
| `kubectl scale deployment <name> --replicas=5` | Scale tay | `kubectl scale deployment web --replicas=5` |
| `kubectl rollout status deployment/<name>` | Theo dõi rollout | `kubectl rollout status deployment/web` |
| `kubectl rollout history deployment/<name>` | Lịch sử version | `kubectl rollout history deployment/web` |
| `kubectl rollout undo deployment/<name>` | Rollback 1 bước | `kubectl rollout undo deployment/web` |
| `kubectl rollout undo deployment/<name> --to-revision=3` | Về revision cụ thể | `kubectl rollout undo deployment/web --to-revision=3` |
| `kubectl rollout restart deployment/<name>` | Restart Pod (vd pick up ConfigMap mới) | `kubectl rollout restart deployment/web` |
| `kubectl set image deployment/<name> <container>=<new-img>` | Update image | `kubectl set image deployment/web nginx=nginx:1.25` |
| `kubectl edit deployment <name>` | Edit YAML live | `kubectl edit deployment web` |

Chi tiết: [Module 03 — Deployment](03-deployment.vi.md).

---

## 🌐 Service

| Lệnh | Giải thích | Ví dụ |
| --- | --- | --- |
| `kubectl expose deployment <name> --port=80 --target-port=8080` | Tạo ClusterIP Service nhanh | `kubectl expose deployment web --port=80` |
| `kubectl get svc` | List Service | `kubectl get svc` |
| `kubectl get endpoints <svc>` | **Pod nào đang nhận traffic** từ Service | `kubectl get endpoints web` |
| `kubectl describe svc <name>` | Chi tiết Service | `kubectl describe svc web` |
| `kubectl get svc <name> -o yaml` | Full YAML | `kubectl get svc web -o yaml` |

Type Service:
- `ClusterIP` (default): chỉ nội cluster.
- `NodePort`: expose port ở mỗi node (30000-32767).
- `LoadBalancer`: cloud provider tạo LB (EKS/GKE).
- `ExternalName`: alias DNS tới external service.

Chi tiết: [Module 04 — Service](04-service-va-dns.vi.md).

---

## ⚙ ConfigMap & Secret

| Lệnh | Giải thích | Ví dụ |
| --- | --- | --- |
| `kubectl create configmap <name> --from-literal=KEY=value` | Từ key-value | `kubectl create cm db-config --from-literal=HOST=postgres` |
| `kubectl create configmap <name> --from-file=<file>` | Từ file | `kubectl create cm app-cfg --from-file=config.yaml` |
| `kubectl create configmap <name> --from-env-file=.env` | Từ `.env` | `kubectl create cm env-cfg --from-env-file=.env` |
| `kubectl create secret generic <name> --from-literal=KEY=val` | Secret từ literal | `kubectl create secret generic db-pass --from-literal=PASSWORD=s3cr3t` |
| `kubectl create secret generic <name> --from-file=<file>` | Secret từ file | `kubectl create secret generic tls --from-file=cert.pem` |
| `kubectl create secret docker-registry <name> --docker-server=... --docker-username=... --docker-password=...` | Image pull secret | `kubectl create secret docker-registry regcred --docker-server=ghcr.io --docker-username=u --docker-password=p` |
| `kubectl create secret tls <name> --cert=cert.pem --key=key.pem` | TLS secret | `kubectl create secret tls web-tls --cert=tls.crt --key=tls.key` |
| `kubectl get configmap` | List | `kubectl get cm` |
| `kubectl get secret` | List | `kubectl get secret` |
| `kubectl get secret <name> -o jsonpath='{.data.PASSWORD}' \| base64 -d` | Decode value | `kubectl get secret db-pass -o jsonpath='{.data.PASSWORD}' \| base64 -d` |
| `kubectl edit cm <name>` | Edit live | `kubectl edit cm db-config` |

Chi tiết: [Module 05 — ConfigMap & Secret](05-configmap-va-secret.vi.md).

---

## 💾 PVC & Volume

| Lệnh | Giải thích | Ví dụ |
| --- | --- | --- |
| `kubectl get pvc` | List PVC | `kubectl get pvc` |
| `kubectl get pv` | List PV (cluster-scope) | `kubectl get pv` |
| `kubectl get storageclass` | StorageClass | `kubectl get sc` |
| `kubectl describe pvc <name>` | Status (Bound? Pending?), Events | `kubectl describe pvc data-pvc` |

Chi tiết: [Module 06 — Volume](06-volume-va-pvc.vi.md).

---

## 🚪 Ingress

| Lệnh | Giải thích | Ví dụ |
| --- | --- | --- |
| `kubectl get ingress` | List | `kubectl get ing` |
| `kubectl describe ingress <name>` | Rules, backend services | `kubectl describe ing web` |
| `kubectl get ing <name> -o yaml` | Full YAML | `kubectl get ing web -o yaml` |

Verify nginx ingress controller:
```bash
kubectl get pods -n ingress-nginx
kubectl get svc -n ingress-nginx
```

Chi tiết: [Module 07 — Ingress](07-ingress.vi.md).

---

## 🫀 Probe

Readiness / Liveness / Startup trong Pod/Deployment template:

```yaml
containers:
- name: app
  readinessProbe:                    # có cho Service route traffic?
    httpGet:
      path: /healthz
      port: 8080
    initialDelaySeconds: 5
    periodSeconds: 3
  livenessProbe:                     # còn sống? Fail → K8s restart container
    httpGet:
      path: /healthz
      port: 8080
    initialDelaySeconds: 30
    periodSeconds: 10
  startupProbe:                      # app khởi động chậm? Disable live/ready cho tới khi startup pass
    httpGet:
      path: /healthz
      port: 8080
    failureThreshold: 30
    periodSeconds: 5
```

Debug probe fail: `kubectl describe pod <pod>` → Events sẽ thấy "Readiness probe failed".

Chi tiết: [Module 08 — Probe](08-probe.vi.md).

---

## 🔍 Debug & Troubleshoot

### Describe (hồ sơ bệnh án)

| Lệnh | Giải thích | Ví dụ |
| --- | --- | --- |
| `kubectl describe pod <name>` | Pod details + Events | `kubectl describe pod web-xxx` |
| `kubectl describe deployment <name>` | Deployment + Events | `kubectl describe deploy web` |
| `kubectl describe svc <name>` | Service + Endpoints | `kubectl describe svc web` |
| `kubectl describe node <name>` | Node capacity, taints | `kubectl describe node orbstack` |

### Explain (docs inline)

| Lệnh | Giải thích | Ví dụ |
| --- | --- | --- |
| `kubectl explain pod.spec.containers` | Docs field YAML | `kubectl explain pod.spec.containers` |
| `kubectl explain deployment --recursive` | Toàn bộ fields | `kubectl explain deployment --recursive \| less` |

### `top` — resource usage

| Lệnh | Giải thích | Ví dụ |
| --- | --- | --- |
| `kubectl top nodes` | CPU/mem mỗi node | `kubectl top nodes` |
| `kubectl top pods` | CPU/mem mỗi Pod | `kubectl top pods` |
| `kubectl top pods -A --sort-by=cpu` | Sort theo CPU, all ns | `kubectl top pods -A --sort-by=memory` |

(Cần metrics-server cài trước.)

Chi tiết: [Module 09 — Debug Pod](09-debug-pod.vi.md).

---

## 📜 Events & Logs

### Events

| Lệnh | Giải thích | Ví dụ |
| --- | --- | --- |
| `kubectl get events --sort-by='.lastTimestamp'` | All events, sort theo time | `kubectl get events --sort-by='.lastTimestamp'` |
| `kubectl get events --field-selector involvedObject.name=<pod>` | Events của 1 Pod | `kubectl get events --field-selector involvedObject.name=my-pod` |
| `kubectl get events --field-selector type=Warning` | Chỉ Warning | `kubectl get events --field-selector type=Warning` |
| `kubectl get events --watch` | Stream real-time | `kubectl get events -w` |

### Logs

| Lệnh | Giải thích | Ví dụ |
| --- | --- | --- |
| `kubectl logs <pod>` | stdout/stderr | `kubectl logs web-xxx` |
| `kubectl logs <pod> -f` | Follow (tail -f) | `kubectl logs web-xxx -f` |
| `kubectl logs <pod> --previous` | Log lần crash TRƯỚC (cho CrashLoop) | `kubectl logs web-xxx --previous` |
| `kubectl logs <pod> -c <container>` | Multi-container | `kubectl logs web-xxx -c sidecar` |
| `kubectl logs <pod> --tail=50` | 50 dòng cuối | `kubectl logs web-xxx --tail=100` |
| `kubectl logs <pod> --since=10m` | 10 phút qua | `kubectl logs web-xxx --since=1h` |
| `kubectl logs <pod> --timestamps` | Thêm timestamp | `kubectl logs web-xxx -t` |
| `kubectl logs -l app=web --tail=50` | All Pod có label app=web | `kubectl logs -l app=web --tail=50` |

> [!IMPORTANT]
> **CrashLoop → luôn dùng `--previous`**. Container hiện tại vừa start chưa log gì, log thật ở lần chết trước.

---

## 🎯 Helm

| Lệnh | Giải thích |
| --- | --- |
| `helm repo add <name> <url>` / `helm repo update` | Add repo + refresh index |
| `helm search repo <keyword>` / `helm search hub <keyword>` | Search trong repo local / Artifact Hub |
| `helm install <release> <chart>` | Install chart thành release |
| `helm install ... -f values.yaml --set key=value` | Override values từ file hoặc inline |
| `helm install ... --atomic --wait --timeout 5m` | **Prod recipe**: rollback nếu fail |
| `helm install ... --dry-run --debug` | Render + validate, không apply |
| `helm upgrade --install <release> <chart>` | Install nếu chưa có, upgrade nếu có (idempotent) |
| `helm rollback <release> [revision]` | Về revision trước (hoặc cụ thể) |
| `helm uninstall <release>` | Gỡ release |
| `helm list [-A]` | Release trong namespace (hoặc all) |
| `helm status <release>` / `helm history <release>` | Status + lịch sử revision |
| `helm get values <release>` / `helm get manifest <release>` | Values đang dùng + YAML rendered |
| `helm create <name>` | Scaffold chart mới |
| `helm lint <chart>` / `helm template <release> <chart>` | Kiểm syntax / render YAML |
| `helm package <chart>` / `helm push <tgz> oci://<reg>` | Tạo .tgz / push OCI registry |

Chi tiết: [Module 10 — Helm](10-helm.vi.md).

---

## 🪪 RBAC & ServiceAccount

| Lệnh | Giải thích |
| --- | --- |
| `kubectl create serviceaccount <name>` | Tạo SA (identity cho Pod) |
| `kubectl get sa` / `kubectl get sa <name> -o yaml` | List SA / chi tiết |
| `kubectl create role <name> --verb=get,list --resource=pods` | Tạo Role (namespace-scope) |
| `kubectl create clusterrole <name> --verb=get --resource=nodes` | Tạo ClusterRole |
| `kubectl create rolebinding <name> --role=<r> --serviceaccount=<ns>:<sa>` | Bind Role với SA |
| `kubectl create clusterrolebinding <name> --clusterrole=<cr> --user=<u>` | ClusterRoleBinding |
| `kubectl get role` / `kubectl get clusterrole` / `kubectl get rolebinding` / `kubectl get clusterrolebinding` | List |
| `kubectl auth can-i <verb> <resource>` | Tôi có quyền không? |
| `kubectl auth can-i --list` | List mọi quyền của tôi |
| `kubectl auth can-i <verb> <res> --as=system:serviceaccount:<ns>:<sa>` | Impersonate check quyền SA |
| `kubectl auth can-i '*' '*' --as=<user>` | User có cluster-admin không? |

Chi tiết: [Module 11 — RBAC](11-rbac-va-serviceaccount.vi.md).

---

## 📈 HPA & Job/CronJob

| Lệnh | Giải thích |
| --- | --- |
| `kubectl autoscale deployment <name> --cpu-percent=70 --min=2 --max=10` | Tạo HPA nhanh (cần metrics-server + Pod có `requests`) |
| `kubectl get hpa` / `kubectl describe hpa <name>` | List / chi tiết + Events scale |
| `kubectl create job <name> --image=<img> -- <cmd>` | Tạo Job (chạy đến hoàn thành) |
| `kubectl get jobs` / `kubectl logs job/<name>` | List / log Pod của Job |
| `kubectl get pods -l job-name=<name>` | Pod thuộc Job |
| `kubectl create cronjob <name> --image=<img> --schedule="*/5 * * * *" -- <cmd>` | Tạo CronJob |
| `kubectl get cj` / `kubectl describe cj <name>` | List / chi tiết |
| `kubectl create job --from=cronjob/<name> manual-$(date +%s)` | Trigger CronJob manual |
| `kubectl patch cj <name> -p '{"spec":{"suspend":true}}'` | Suspend (pause) CronJob |

Chi tiết: [Module 12 — HPA & Job](12-hpa-va-job.vi.md).

---

## 🧹 Cleanup

### Xoá có target

| Lệnh | Giải thích | Ví dụ |
| --- | --- | --- |
| `kubectl delete <kind> <name>` | Xoá 1 object | `kubectl delete pod web-xxx` |
| `kubectl delete -f <file.yaml>` | Xoá theo YAML | `kubectl delete -f deployment.yaml` |
| `kubectl delete <kind> --all` | Xoá all trong namespace | `kubectl delete pods --all` |
| `kubectl delete namespace <ns>` | Xoá namespace + MỌI resource trong đó | `kubectl delete ns lab10` |
| `kubectl delete <kind> -l <selector>` | Xoá theo label | `kubectl delete pods -l app=web` |

### Grace period

| Flag | Giải thích |
| --- | --- |
| `--grace-period=0 --force` | Force xoá ngay (không chờ terminationGracePeriod) — dùng khi Pod "stuck Terminating" |
| `--wait=false` | Không chờ xác nhận xoá xong |

### Sanity check trước khi xoá

```bash
kubectl get <kind> <name>                           # xác nhận tồn tại + thông tin
kubectl describe <kind> <name> | grep -A3 Finaliz   # check finalizer (nếu có, delete sẽ stuck)
```

---

## 🧭 Decision tree debug

```mermaid
flowchart TD
    A[App lỗi: 500/503/timeout] --> B[kubectl get pods -o wide]
    B --> Q1{STATUS?}

    Q1 -->|Pending| P[describe pod<br/>Events: FailedScheduling?<br/>→ resource/affinity/PVC]
    Q1 -->|ContainerCreating stuck| CC[describe pod<br/>Events: FailedMount?<br/>→ Secret/CM/PVC missing]
    Q1 -->|ImagePullBackOff| IP[describe pod<br/>Events: image name? auth?]
    Q1 -->|CrashLoopBackOff| CL[logs --previous<br/>describe → Last State<br/>→ OOM? ExitCode?]
    Q1 -->|Running 0/1 Ready| R0[describe → Conditions<br/>Events: Readiness probe failed<br/>exec + curl probe URL]
    Q1 -->|Running 1/1 nhưng app vẫn lỗi| R1[get endpoints svc<br/>→ selector match?<br/>→ NetworkPolicy?<br/>→ Ingress rules?]

    P --> FIX[Fix YAML → kubectl apply]
    CC --> FIX
    IP --> FIX
    CL --> FIX
    R0 --> FIX
    R1 --> FIX

    FIX --> V[Verify: kubectl get pods<br/>+ smoke test]

    style A fill:#f8d7da,stroke:#721c24,color:#000
    style B fill:#d1ecf1,stroke:#0c5460,color:#000
    style FIX fill:#d4edda,stroke:#155724,color:#000
    style V fill:#d4edda,stroke:#155724,color:#000
    style P fill:#fff3cd,stroke:#856404,color:#000
    style CC fill:#fff3cd,stroke:#856404,color:#000
    style IP fill:#fff3cd,stroke:#856404,color:#000
    style CL fill:#fff3cd,stroke:#856404,color:#000
    style R0 fill:#fff3cd,stroke:#856404,color:#000
    style R1 fill:#fff3cd,stroke:#856404,color:#000
```

> [!TIP]
> In cây này dán cạnh màn hình. Khi hoảng, mắt tìm nhánh phù hợp → bớt panic.

---

## 🚦 Bảng an toàn lệnh

| Lệnh | Mức | Giải thích |
| --- | :---: | --- |
| `kubectl get ...` | 🟢 | Read-only |
| `kubectl describe ...` | 🟢 | Read-only |
| `kubectl logs ...` | 🟢 | Read-only |
| `kubectl top ...` | 🟢 | Read-only |
| `kubectl explain ...` | 🟢 | Docs, offline |
| `kubectl auth can-i ...` | 🟢 | Check quyền, không thay đổi |
| `kubectl config get-contexts` | 🟢 | Read-only |
| `kubectl exec -it ... -- sh` | 🟡 | Trong Pod có thể chạy lệnh destructive |
| `kubectl port-forward` | 🟡 | Expose service local, cẩn thận với prod cluster |
| `kubectl cp` | 🟡 | Ghi file vào Pod/local, cẩn thận đường dẫn |
| `helm list` / `status` / `get` | 🟢 | Read-only |
| `helm template` / `lint` / `--dry-run` | 🟢 | Không apply |
| `kubectl apply -f ...` | 🟡 | Tạo/update — verify YAML trước |
| `kubectl create ...` | 🟡 | Tạo — fail nếu đã tồn tại |
| `kubectl edit ...` | 🟡 | Edit live — không peer-review, dễ typo |
| `kubectl patch ...` | 🟡 | Patch live |
| `kubectl scale ...` | 🟡 | Thay số replica — ảnh hưởng availability |
| `kubectl rollout restart ...` | 🟡 | Restart Pod — giây downtime nếu không có HA |
| `helm install / upgrade` | 🟡 | Dùng `--atomic --wait` để tự rollback nếu fail |
| `kubectl delete pod <name>` | 🟡 | Pod sẽ bị tạo lại bởi Deployment — thường OK |
| `kubectl delete deployment <name>` | 🔴 | Mất Deployment + Pod — downtime |
| `kubectl delete pvc <name>` | 🔴 | **Mất data** (nếu StorageClass `Delete` reclaim policy) |
| `kubectl delete namespace <name>` | 🔴 | **Mất mọi resource** trong namespace (Pod, Service, PVC, Secret...) |
| `kubectl delete pods --all -n <ns>` | 🔴 | Xoá mọi Pod ns — nếu không có Deployment thì vĩnh viễn |
| `helm uninstall <release>` | 🔴 | Xoá mọi resource chart đã tạo |
| `kubectl --as=... delete ...` | 🔴🔴 | Impersonate + delete — audit log ghi user khác |
| `kubectl apply -f <remote-url>` | 🔴 | Apply YAML lạ từ internet — có thể là backdoor |

### Nguyên tắc an toàn

> [!CAUTION]
> Trước mỗi lệnh 🔴, trả lời 3 câu:
> 1. **Context đúng chưa?** (`kubectl config current-context` — không nhầm prod)
> 2. **Namespace đúng chưa?** (`kubectl config view --minify | grep namespace`)
> 3. **Có backup chưa?** (PVC → snapshot? Secret → vault?)
>
> Không chắc câu nào → dừng. Dùng `--dry-run=client` trước:
> ```bash
> kubectl delete namespace prod --dry-run=client
> ```

---

## 📚 Link tới các module

| Việc | Module |
| --- | --- |
| Setup cluster OrbStack | [00](00-setup.vi.md) |
| Hiểu K8s là gì | [01](01-k8s-la-gi.vi.md) |
| Pod đầu tiên | [02](02-pod-dau-tien.vi.md) |
| Deployment | [03](03-deployment.vi.md) |
| Service & DNS | [04](04-service-va-dns.vi.md) |
| ConfigMap & Secret | [05](05-configmap-va-secret.vi.md) |
| Volume & PVC | [06](06-volume-va-pvc.vi.md) |
| Ingress | [07](07-ingress.vi.md) |
| Probe | [08](08-probe.vi.md) |
| Debug Pod | [09](09-debug-pod.vi.md) |
| Helm | [10](10-helm.vi.md) |
| RBAC & SA | [11](11-rbac-va-serviceaccount.vi.md) |
| HPA & Job/CronJob | [12](12-hpa-va-job.vi.md) |

---

**Về trang chính:** [README](README.vi.md)
