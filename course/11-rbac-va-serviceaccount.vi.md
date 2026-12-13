# 11. RBAC & ServiceAccount — Ai được làm gì

**Mục tiêu:** Sau module này, bạn **hiểu vì sao không nên cho mọi Pod permission `cluster-admin`**, viết được Role/RoleBinding tối thiểu cho Pod cần gọi K8s API, dùng `kubectl auth can-i` để verify quyền, và nhận ra pitfall phổ biến (grant `*` verbs, mismatch singular/plural resource, namespace-scope vs cluster-scope). Bạn phân biệt được **ServiceAccount** (identity cho Pod/app) vs **User** (identity cho người).

Đây là module **security cốt lõi**. Lab 11 sẽ dạy bạn "least privilege" thực tế — nguyên tắc vàng ai làm prod phải thuộc.

## 🤔 Các từ cần biết trước

| Từ | Nghĩa (plain language) |
| --- | --- |
| **Authentication** (authn) | "Bạn là ai?" — kiểm identity. Cert, token, OIDC. |
| **Authorization** (authz) | "Bạn được làm gì?" — kiểm permission. RBAC xử lý phần này. |
| **ServiceAccount** (SA) | Identity cho **Pod / app** gọi K8s API. Mỗi namespace có `default` SA. |
| **User / Group** | Identity cho **người** (dev, SRE). K8s không quản user — phải tích hợp cert/OIDC/SSO. |
| **Role** | Danh sách quyền trong **1 namespace**. "Được get/list pods ở namespace dev". |
| **ClusterRole** | Danh sách quyền **cluster-wide** (hoặc dùng cho resource cluster-scope như nodes, namespaces). |
| **RoleBinding** | Gắn 1 Role với 1 subject (user/group/SA) trong 1 namespace. |
| **ClusterRoleBinding** | Gắn 1 ClusterRole với subject, có hiệu lực **toàn cluster**. |
| **Verb** | Hành động: `get`, `list`, `watch`, `create`, `update`, `patch`, `delete`, `deletecollection`. |
| **Resource** | Đối tượng K8s: `pods`, `services`, `deployments.apps`... (plural, lowercase). |
| **Subject** | Ai nhận quyền: User, Group, hoặc ServiceAccount. |
| **Impersonation** | Tạm gọi API "đóng vai" user khác (cần quyền `impersonate`). |
| **Least privilege** | Nguyên tắc: cho đúng quyền tối thiểu cần làm việc, không hơn. |

## 🏢 Analogy cốt lõi — **RBAC = thẻ ra vào toà nhà**

> [!IMPORTANT]
> Imagine toà nhà công ty có 20 phòng. Không ai có chìa khoá mở tất cả — nguy hiểm. Mỗi loại thẻ mở **những phòng cụ thể**:
> - **Thẻ dev** (xanh): mở phòng dev + canteen
> - **Thẻ SRE** (vàng): mở dev + prod + server room
> - **Thẻ CEO** (vàng kim): mở mọi phòng
> - **Thẻ khách** (trắng): chỉ mở lobby + toilet
>
> Thẻ = **Role**. Ai nhận thẻ = **Subject** (nhân viên, Pod). Gắn thẻ cho người = **RoleBinding**.
>
> **Nguyên tắc vàng**: không ai tự nhiên cấp "thẻ CEO". Luôn **cấp tối thiểu** (least privilege). Nếu dev chỉ cần xem phòng server (không được đụng), cấp thẻ "SRE read-only", không cấp "SRE full".

Tương tự: **ServiceAccount** = thẻ cho **robot** (Pod, CI runner). Robot cũng cần thẻ. Mặc định mỗi namespace có SA `default` — thẻ **không có quyền gì** (an toàn). Nếu Pod cần gọi K8s API (list pods, create ConfigMap), bạn tạo SA + Role + Binding cho Pod đó.

## 🎬 Scenario — "Backup job xoá hết prod lúc 2h sáng"

**WHO**: Bạn, SRE nhận bàn giao K8s cluster từ cty cũ.
**WHAT**: Dev viết CronJob backup DB. Dev `kubectl apply` được vì có quyền admin. Nhưng CronJob dùng ServiceAccount có binding `cluster-admin` (do dev "cho chắc").
**WHEN**: Tuần trước, CronJob bị bug — thay vì backup, nó chạy `kubectl delete pvc --all` do script typo.

Kết quả: **toàn bộ PVC prod bị xoá**. Vì SA có `cluster-admin`, API không chặn. Backup khôi phục 4 tiếng, mất 2 tiếng data. Outage $50k.

**Root cause**: không phải bug code (bug code luôn có). Root cause: **quyền quá rộng**. Nếu SA của CronJob chỉ có quyền `create jobs` + `get secrets/db-backup` → `delete pvc` sẽ bị API server **từ chối** ngay, bug không có hậu quả.

Module này dạy bạn làm sao để "bug code không thành thảm hoạ" — thông qua least privilege.

## 🪪 ServiceAccount — identity cho Pod

### Default behavior

Mặc định mỗi Pod có SA `default` của namespace:

```bash
kubectl run my-pod --image=nginx -o yaml --dry-run=client | grep -A2 serviceAccount
#   serviceAccount: default
#   serviceAccountName: default
```

SA `default` **không có permission gì** với K8s API (an toàn out-of-box). Nếu Pod không gọi K8s API → không cần làm gì.

### Kiểm từ trong Pod

K8s tự mount token vào Pod ở `/var/run/secrets/kubernetes.io/serviceaccount/`:

```bash
kubectl exec my-pod -- ls /var/run/secrets/kubernetes.io/serviceaccount/
# ca.crt      namespace   token

kubectl exec my-pod -- cat /var/run/secrets/kubernetes.io/serviceaccount/token | head -c 50
# eyJhbGciOiJSUzI1NiIsImtpZC...                ← JWT token
```

App dùng token này để auth với K8s API (ở URL `https://kubernetes.default.svc`). Gọi API:

```bash
TOKEN=$(cat /var/run/secrets/kubernetes.io/serviceaccount/token)
CA=/var/run/secrets/kubernetes.io/serviceaccount/ca.crt
curl -s --cacert $CA -H "Authorization: Bearer $TOKEN" \
  https://kubernetes.default.svc/api/v1/namespaces/default/pods
# {"kind":"Status","status":"Failure","reason":"Forbidden",...}
```

Default SA → `Forbidden`. OK: least privilege đang hoạt động.

### Tạo SA riêng

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: my-app-sa                # tên SA
  namespace: default
```

Gắn vào Pod:
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: my-app
spec:
  serviceAccountName: my-app-sa  # dùng SA này thay vì default
  containers:
  - name: app
    image: ...
```

Giờ Pod gọi API với token của `my-app-sa` — nhưng vẫn **không có quyền** (SA mới chưa có Role). Phải cấp.

### Tắt auto-mount token (nếu không cần)

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: no-api-sa
automountServiceAccountToken: false       # Pod không mount token
```

Dùng cho Pod không bao giờ cần gọi K8s API (99% app bình thường). An toàn hơn — nếu Pod bị compromise, attacker không có token để leverage.

## 🗝 Role — list quyền trong namespace

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  namespace: default                        # Role chỉ tác dụng trong namespace này
  name: pod-reader
rules:
- apiGroups: [""]                           # "" = core API group (pods, services, cm, secret)
  resources: ["pods"]                       # plural, lowercase
  verbs: ["get", "list", "watch"]           # chỉ đọc, không được tạo/xoá
```

Giải thích:
- `apiGroups`: group của resource. `""` = core (pods, services...). `"apps"` = Deployment/StatefulSet. `"networking.k8s.io"` = Ingress.
- `resources`: **plural, lowercase**. `pods` ĐÚNG, `Pod` hoặc `pod` SAI.
- `verbs`: hành động được phép. Xem bảng dưới.

### Verbs — mỗi verb làm gì

| Verb | HTTP method | Nghĩa |
| --- | --- | --- |
| `get` | GET /resource/name | Đọc 1 object cụ thể |
| `list` | GET /resource | Liệt kê all objects |
| `watch` | GET /resource?watch=true | Stream event (tạo/sửa/xoá) |
| `create` | POST /resource | Tạo mới |
| `update` | PUT /resource/name | Replace toàn bộ object |
| `patch` | PATCH /resource/name | Sửa 1 phần |
| `delete` | DELETE /resource/name | Xoá 1 object |
| `deletecollection` | DELETE /resource | Xoá tất cả (dangerous) |

Shortcut `verbs: ["*"]` = tất cả. **ĐỪNG DÙNG** trừ khi admin thật sự.

### Resources — tìm tên đúng

```bash
kubectl api-resources
# NAME                SHORTNAMES  APIVERSION         NAMESPACED   KIND
# pods                po          v1                 true         Pod
# services            svc         v1                 true         Service
# deployments         deploy      apps/v1            true         Deployment
# ingresses           ing         networking.k8s.io/v1  true     Ingress
# nodes               no          v1                 false        Node       ← cluster-scope
# namespaces          ns          v1                 false        Namespace  ← cluster-scope
```

Cột `NAME` = resource name (plural). Cột `APIVERSION` = `apiGroups` trong Role (`v1` = `""`, `apps/v1` = `"apps"`).

> [!CAUTION]
> **Pitfall #1**: viết `resources: ["pod"]` (singular) → RBAC fail silent. Luôn plural: `pods`.
>
> **Pitfall #2**: Resource cluster-scope (Node, Namespace, PersistentVolume) **không dùng được với Role** (Role chỉ namespace-scope). Phải dùng **ClusterRole**.

## 🔗 RoleBinding — gắn Role với Subject

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  namespace: default                         # bind trong namespace nào
  name: my-app-can-read-pods
subjects:
- kind: ServiceAccount
  name: my-app-sa                            # SA nào
  namespace: default
roleRef:
  kind: Role                                 # Role (không phải ClusterRole)
  name: pod-reader                           # tên Role tạo ở trên
  apiGroup: rbac.authorization.k8s.io
```

Giải thích:
- `subjects`: list ai nhận quyền. Có thể là User, Group, hoặc ServiceAccount.
- `roleRef.kind`: `Role` hoặc `ClusterRole`. Nếu `Role` → chỉ hiệu lực trong namespace của RoleBinding.
- `roleRef.name`: tên Role.

Giờ Pod `my-app` (chạy với SA `my-app-sa`) có quyền `get/list/watch pods` trong namespace `default`.

### ClusterRole + ClusterRoleBinding

Cho quyền **cluster-wide**:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: pod-reader-global                    # không có namespace
rules:
- apiGroups: [""]
  resources: ["pods"]
  verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: devs-can-read-all-pods
subjects:
- kind: Group
  name: devs                                 # group OIDC "devs" (hoặc cert CN=devs)
  apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: ClusterRole
  name: pod-reader-global
  apiGroup: rbac.authorization.k8s.io
```

Tất cả user trong group `devs` có thể đọc pods ở **mọi namespace**.

### Combo: ClusterRole + RoleBinding

Đây là **best practice**: định nghĩa ClusterRole chung (reusable), bind bằng RoleBinding trong từng namespace:

```yaml
# Định nghĩa 1 lần
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: deployment-manager
rules:
- apiGroups: ["apps"]
  resources: ["deployments"]
  verbs: ["get", "list", "create", "update", "patch", "delete"]
---
# Bind cho team-a chỉ trong namespace team-a
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  namespace: team-a
  name: team-a-can-manage-deployments
subjects:
- kind: Group
  name: team-a
  apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: ClusterRole
  name: deployment-manager                   # ClusterRole, nhưng binding là RoleBinding → chỉ hiệu lực trong team-a
  apiGroup: rbac.authorization.k8s.io
```

> [!TIP]
> **Mẫu hay**: định nghĩa ClusterRole 1 lần cho mỗi "job function" (viewer, deployer, admin). Cấp bằng RoleBinding trong namespace. Khi team mới join → chỉ cần tạo RoleBinding mới, không viết lại Role.

## ✅ `kubectl auth can-i` — verify quyền

```bash
# Tôi có quyền gì?
kubectl auth can-i get pods
# yes

kubectl auth can-i delete pods
# yes

kubectl auth can-i create nodes
# no

# Liệt kê mọi quyền của tôi
kubectl auth can-i --list
# Resources              Non-Resource URLs   Resource Names   Verbs
# ...                    [/api/*]            []               [get]
# pods                   []                  []               [get list watch create ...]

# Check quyền của SA khác (impersonation)
kubectl auth can-i get pods --as=system:serviceaccount:default:my-app-sa
# yes

kubectl auth can-i delete pods --as=system:serviceaccount:default:my-app-sa
# no                                 ← đúng ý: chỉ get/list/watch

kubectl auth can-i '*' '*' --as=system:serviceaccount:kube-system:default
# no
```

`--as=<user>` = impersonation. Cần quyền `impersonate` (thường chỉ cluster-admin có).

`system:serviceaccount:<namespace>:<sa-name>` = format tên SA khi dùng cho RBAC subject hoặc `--as`.

> [!IMPORTANT]
> **`can-i` là bạn thân** khi debug RBAC. Trước khi deploy Pod với SA mới, chạy `can-i` để verify từ outside. Sau khi Pod chạy, nếu app báo `Forbidden`, `can-i --as=system:serviceaccount:...` giúp confirm là RBAC hay là lỗi khác.

## 👤 External user — cert, OIDC, token

K8s **không có database user**. User được provision ngoài cluster:

### 1) Client certificate

```bash
# Dev tự tạo key + CSR
openssl req -new -newkey rsa:2048 -nodes -keyout dev.key -out dev.csr \
  -subj "/CN=dev-alice/O=team-a"
# CN = username. O = group.
```

Admin ký cert bằng CA cluster, gửi lại cho dev. Dev config `~/.kube/config` dùng cert này. K8s đọc CN → authenticate thành user `dev-alice`, group `team-a`.

Pros: không cần server ngoài. Cons: khó revoke (phải thêm CRL), không rotate dễ.

### 2) OIDC (OpenID Connect) — best practice

Tích hợp với SSO (Google Workspace, Azure AD, Okta, Dex). Flow:

```
Dev --(SSO login)--> Identity Provider (Google) --(token)--> kubectl --(token)--> API server --(verify token)--> allow
```

API server config `--oidc-issuer-url`, `--oidc-client-id`. Group từ token (`groups` claim) được K8s dùng như subject trong RBAC.

Pros: SSO có sẵn (MFA, offboarding tự động). Cons: cần setup phức tạp hơn.

### 3) Static token (DEV only)

File `--token-auth-file=tokens.csv` ở API server. Mỗi dòng `token,user,uid,"group1,group2"`. **Không dùng prod** — không revoke, không rotate.

### 4) ServiceAccount token (dùng cho robot)

Đã nói ở phần SA. Dùng cho **Pod / CI / tool bên trong cluster**. Không dùng cho người.

> [!TIP]
> **Rule**: người → OIDC (hoặc cert). Robot → ServiceAccount. Đừng dùng lẫn.

## 🕵 Audit log (brief)

Admin cluster bật audit log, API server ghi **mọi API call**:

```json
{
  "kind": "Event",
  "verb": "delete",
  "user": {"username": "dev-alice", "groups": ["team-a"]},
  "objectRef": {"resource": "pods", "name": "my-pod", "namespace": "prod"},
  "stage": "ResponseComplete",
  "responseStatus": {"code": 200},
  "requestReceivedTimestamp": "2026-12-13T03:15:22Z"
}
```

Khi xảy ra incident ("ai xoá Deployment prod lúc 3h sáng?"), audit log trả lời chính xác. Cấu hình audit policy phức tạp — thường cluster managed (EKS/GKE) có sẵn. Dev không cần cấu hình, nhưng cần **biết là nó tồn tại** → hiểu "hành động bạn làm được track".

## ⚠ Pitfalls phổ biến

### Pitfall 1 — Grant `*` verbs on `*` resources

```yaml
# ĐỪNG
- apiGroups: ["*"]
  resources: ["*"]
  verbs: ["*"]
# → tương đương cluster-admin. 1 bug trong app = destroy cluster.
```

Luôn **enumerate** resources + verbs cần. Khởi đầu từ "không gì", thêm dần khi app báo Forbidden.

### Pitfall 2 — Resource plural vs singular

```yaml
# SAI
resources: ["pod"]            # không hiệu lực — K8s dùng "pods"

# ĐÚNG
resources: ["pods"]
```

Check bằng `kubectl api-resources` cột NAME.

### Pitfall 3 — Role cho resource cluster-scope

```yaml
# SAI
kind: Role                    # Role = namespace-scope
rules:
- resources: ["nodes"]        # nodes = cluster-scope → không match
  verbs: ["get"]
# → RBAC không work, user vẫn Forbidden khi get nodes
```

Phải dùng `ClusterRole` cho `nodes`, `namespaces`, `clusterroles`, `persistentvolumes`.

### Pitfall 4 — apiGroup sai

Deployment thuộc `apps`, không phải core:

```yaml
# SAI
- apiGroups: [""]             # core = pods, services
  resources: ["deployments"]  # deployments không ở core → không match

# ĐÚNG
- apiGroups: ["apps"]
  resources: ["deployments"]
```

Check bằng `kubectl api-resources` cột APIVERSION.

### Pitfall 5 — Binding wrong namespace

```yaml
kind: RoleBinding
metadata:
  namespace: default          # ← binding ở default
subjects:
- kind: ServiceAccount
  name: my-sa
  namespace: prod             # ← SA ở prod
# → binding không work: SA prod không nhận được Role trong default
```

RoleBinding và Role phải cùng namespace. SA có thể ở namespace khác (viết đầy đủ `namespace`), nhưng quyền chỉ áp trong namespace của RoleBinding.

## 🧭 RBAC decision tree

```mermaid
flowchart TD
    A[Pod/User cần quyền gì?] --> Q1{Resource scope?}
    Q1 -->|Namespace-scoped<br/>pods, services, deployments...| N[Dùng Role]
    Q1 -->|Cluster-scoped<br/>nodes, namespaces, PVs| C[Dùng ClusterRole]

    N --> Q2{Áp 1 namespace hay nhiều?}
    Q2 -->|1 namespace| RB1[RoleBinding trong namespace]
    Q2 -->|Nhiều namespace<br/>cùng Role| RB2[Tạo ClusterRole, bind bằng RoleBinding<br/>trong mỗi namespace]

    C --> Q3{Áp 1 namespace hay toàn cluster?}
    Q3 -->|1 namespace| CRB1[RoleBinding + ClusterRole<br/>chỉ hiệu lực trong namespace đó]
    Q3 -->|Toàn cluster| CRB2[ClusterRoleBinding + ClusterRole]

    RB1 --> V[kubectl auth can-i --as=... verify]
    RB2 --> V
    CRB1 --> V
    CRB2 --> V

    style A fill:#d1ecf1,stroke:#0c5460,color:#000
    style N fill:#d4edda,stroke:#155724,color:#000
    style C fill:#fff3cd,stroke:#856404,color:#000
    style V fill:#d4edda,stroke:#155724,color:#000
```

## 🧪 Lab chaos — "Pod xin quyền, cho vừa đủ, không hơn"

### Setup

```bash
kubectl create namespace lab11
kubectl config set-context --current --namespace=lab11
```

### Act 1 — Pod gọi K8s API bị Forbidden

Tạo Pod dùng `kubectl` nội tại (image có sẵn `kubectl`):

```yaml
# pod-list.yaml
apiVersion: v1
kind: Pod
metadata:
  name: pod-lister
spec:
  containers:
  - name: kubectl
    image: bitnami/kubectl:latest
    command: ["sh","-c"]
    args:
    - |
      while true; do
        echo "--- Attempting to list pods ---"
        kubectl get pods 2>&1 | head -5
        sleep 10
      done
```

```bash
kubectl apply -f pod-list.yaml
kubectl logs -f pod-lister
# --- Attempting to list pods ---
# Error from server (Forbidden): pods is forbidden: User "system:serviceaccount:lab11:default" cannot list resource "pods" in API group "" in the namespace "lab11"
```

Rất tốt — default SA không có quyền. **Least privilege đang hoạt động**.

### Act 2 — Cấp quyền tối thiểu

Tạo SA + Role + RoleBinding:

```yaml
# rbac.yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: pod-reader-sa
  namespace: lab11
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  namespace: lab11
  name: pod-reader
rules:
- apiGroups: [""]                   # core API
  resources: ["pods"]               # plural!
  verbs: ["get", "list", "watch"]   # chỉ read
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  namespace: lab11
  name: pod-reader-binding
subjects:
- kind: ServiceAccount
  name: pod-reader-sa
  namespace: lab11
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

```bash
kubectl apply -f rbac.yaml
```

Update Pod dùng SA mới:
```bash
kubectl delete pod pod-lister
```

Edit `pod-list.yaml`, thêm `serviceAccountName: pod-reader-sa`:
```yaml
spec:
  serviceAccountName: pod-reader-sa     # ← thêm dòng này
  containers:
  - name: kubectl
    ...
```

```bash
kubectl apply -f pod-list.yaml
kubectl logs -f pod-lister
# --- Attempting to list pods ---
# NAME          READY   STATUS    RESTARTS   AGE
# pod-lister    1/1     Running   0          5s
```

Pod list được pods — quyền vừa đủ, không thừa.

### Act 3 — Verify từ outside bằng `can-i`

```bash
kubectl auth can-i list pods --as=system:serviceaccount:lab11:pod-reader-sa
# yes

kubectl auth can-i list pods --as=system:serviceaccount:lab11:pod-reader-sa -n other-ns
# no        ← đúng: Role chỉ áp trong lab11

kubectl auth can-i delete pods --as=system:serviceaccount:lab11:pod-reader-sa
# no        ← đúng: chỉ get/list/watch

kubectl auth can-i list services --as=system:serviceaccount:lab11:pod-reader-sa
# no        ← đúng: Role chỉ cho pods
```

Confirmed: least privilege hoạt động.

### Act 4 — Attack surface khi grant cluster-admin

Cố ý grant `cluster-admin` (ĐỪNG LÀM Ở PROD):

```yaml
# bad-binding.yaml (BAD PRACTICE - DEMO)
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: pod-lister-is-god
subjects:
- kind: ServiceAccount
  name: pod-reader-sa
  namespace: lab11
roleRef:
  kind: ClusterRole
  name: cluster-admin            # ← cho quyền tối đa, cực nguy hiểm
  apiGroup: rbac.authorization.k8s.io
```

```bash
kubectl apply -f bad-binding.yaml

kubectl auth can-i '*' '*' --as=system:serviceaccount:lab11:pod-reader-sa
# yes                             ← Pod giờ có thể làm bất cứ gì trong cluster
```

Imagine Pod này bị RCE (remote code execution) qua một bug app. Attacker có quyền `cluster-admin` → delete tất cả, dump mọi Secret, tạo mining pods...

Fix: xoá binding ngay:
```bash
kubectl delete clusterrolebinding pod-lister-is-god

kubectl auth can-i '*' '*' --as=system:serviceaccount:lab11:pod-reader-sa
# no                              ← OK lại
```

**Bài học**: không cấp `cluster-admin` cho app. Luôn enumerate quyền cần, cấp đúng vừa.

### Act 5 — Pitfall singular/plural

Sửa Role sai thành singular:
```bash
kubectl edit role pod-reader
# Sửa resources: ["pod"]     ← singular (sai)
```

Pod vẫn chạy, nhưng:
```bash
kubectl logs pod-lister --tail=5
# Error from server (Forbidden): pods is forbidden...  ← quyền KHÔNG hiệu lực

kubectl auth can-i list pods --as=system:serviceaccount:lab11:pod-reader-sa
# no                              ← confirm
```

Fix: đổi lại `pods`:
```bash
kubectl edit role pod-reader
# resources: ["pods"]
```

```bash
kubectl auth can-i list pods --as=system:serviceaccount:lab11:pod-reader-sa
# yes
```

**Bài học**: luôn **plural**. Nếu RBAC "không work", 90% là typo resource name hoặc apiGroup.

### Act 6 — Pitfall apiGroup sai cho Deployment

Thử thêm quyền list deployments vào Role:

```yaml
# SAI
rules:
- apiGroups: [""]              # ← core, nhưng deployments ở "apps"
  resources: ["deployments"]
  verbs: ["get", "list"]
```

```bash
kubectl edit role pod-reader
# thêm rule trên

kubectl auth can-i list deployments --as=system:serviceaccount:lab11:pod-reader-sa
# no                              ← apiGroup sai
```

Fix: tách thành 2 rule:
```yaml
rules:
- apiGroups: [""]
  resources: ["pods"]
  verbs: ["get", "list", "watch"]
- apiGroups: ["apps"]            # ← group đúng cho Deployment
  resources: ["deployments"]
  verbs: ["get", "list"]
```

```bash
kubectl auth can-i list deployments --as=system:serviceaccount:lab11:pod-reader-sa
# yes
```

### Act 7 — Dọn

```bash
kubectl delete namespace lab11
kubectl config set-context --current --namespace=default
```

### Tóm tắt lab

| Act | Việc | Bài học |
| :---: | --- | --- |
| 1 | Pod default SA → Forbidden | Default an toàn, không có quyền |
| 2 | Tạo SA + Role + RoleBinding | 3 object phối hợp cấp quyền |
| 3 | `can-i --as=...` verify | Luôn verify, không giả định |
| 4 | Grant cluster-admin → nguy hiểm | Attack surface rộng = thảm hoạ khi bug |
| 5 | Singular "pod" → fail silent | Resource **plural** là bắt buộc |
| 6 | apiGroup sai cho Deployment | Deployment ở `apps`, không ở core |
| 7 | Dọn | Clean namespace |

## ✅ Check — sẵn sàng cho Module 12?

- [ ] Giải thích **ServiceAccount** vs **User** — khi nào dùng cái gì.
- [ ] Phân biệt **Role** vs **ClusterRole**, **RoleBinding** vs **ClusterRoleBinding**.
- [ ] Viết được Role + RoleBinding cấp cho SA quyền list pods trong 1 namespace.
- [ ] Dùng `kubectl auth can-i --as=...` để verify quyền.
- [ ] Biết 5 pitfall: `*` verbs/resources, singular/plural, Role cho cluster-scope, apiGroup sai, binding sai namespace.
- [ ] Hiểu vì sao **least privilege** là nguyên tắc vàng.

## 📚 Đọc thêm

- [Kubernetes.io — Using RBAC Authorization](https://kubernetes.io/docs/reference/access-authn-authz/rbac/)
- [Kubernetes.io — Service Accounts](https://kubernetes.io/docs/tasks/configure-pod-container/configure-service-account/)
- [RBAC tool `rakkess`](https://github.com/corneliusweig/rakkess) — list quyền chi tiết hơn `can-i`.
- Blog: *"Kubernetes RBAC: Asking for Forgiveness or Permission"* — Aqua Security.

---

**Tiếp theo:** [Module 12 — HPA & Job/CronJob](12-hpa-va-job.vi.md)
