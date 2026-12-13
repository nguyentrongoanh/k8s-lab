# 10. Helm — Package manager cho Kubernetes

**Mục tiêu:** Sau module này, bạn **hiểu vì sao team K8s nào cũng dùng Helm**, cài được chart có sẵn (podinfo, nginx), viết được chart đơn giản của chính mình, biết khi nào `--atomic --wait` và khi nào `helm rollback` cứu bạn khỏi outage. Bạn phân biệt được **Chart / Release / Repository** — 3 khái niệm cốt lõi — và đọc được Go template trong `templates/*.yaml`.

## 🤔 Các từ cần biết trước

| Từ | Nghĩa (plain language) |
| --- | --- |
| **Chart** | Package chứa template YAML + values mặc định. Giống "công thức nấu ăn". |
| **Release** | 1 lần cài 1 chart vào cluster, có tên riêng. Giống "1 lần nấu món cụ thể". |
| **Repository** | Kho chart (HTTP server hoặc OCI registry). Giống "cuốn sách công thức". |
| **values.yaml** | File biến cho chart (replica count, image tag, resource…). Giống "khẩu vị bạn chọn". |
| **Template** | File YAML có `{{ .Values.foo }}` được render thành YAML thật khi install. |
| **Go template** | Ngôn ngữ template của Go — Helm dùng. Cú pháp `{{ }}`, `{{ if }}`, `{{ range }}`. |
| **Revision** | Mỗi lần install/upgrade = 1 revision. Dùng để rollback. |
| **Hook** | Template chạy ở event cụ thể (pre-install, post-upgrade, test). |
| **Subchart** | Chart khác nằm trong `charts/` của chart chính, deploy cùng. |
| **Helm 3** | Bản hiện tại. Khác Helm 2 (không còn Tiller — server-side agent cũ). |
| **OCI registry** | Chuẩn mới lưu chart ở Docker registry (Harbor, ECR, GHCR) thay vì HTTP. |

## 👨‍🍳 Analogy cốt lõi — **Helm = công thức nấu ăn có biến số**

> [!IMPORTANT]
> **Chart** = **công thức nấu ăn**. "Cách làm phở: nước dùng (bò/gà), bánh phở, thịt, rau thơm, gia vị". Có **chỗ trống** để bạn điền ("nước dùng: `{{ .Values.broth }}`").
>
> **values.yaml** = **khẩu vị bạn chọn**. "Tôi muốn nước dùng bò, ít béo, cay vừa".
>
> **Release** = **một lần nấu món cụ thể**. "Tối nay nấu 1 nồi phở cho 4 người, dùng công thức trên + khẩu vị trên".
>
> **Repository** = **cuốn sách công thức**. Bạn `helm search` trong sách, chọn công thức, nấu.
>
> Nhà hàng chain (McDonald's, KFC) hoạt động chính xác vậy: **1 công thức, nhiều bếp nấu với biến số khác nhau** (size S/M/L, extra cheese, no onion). Không ai viết công thức riêng cho mỗi khách.

## 🤯 Vấn đề Helm giải

Bạn deploy app `myapp` lên 3 môi trường: dev / staging / prod. Khác biệt chỉ là:
- Replica count: dev 1, staging 2, prod 5
- Image tag: dev `:latest`, staging `:rc-123`, prod `:v1.2.3`
- Resource limits: dev 128Mi, prod 1Gi
- Ingress host: `dev.myapp.local`, `staging.myapp.com`, `myapp.com`
- Secret DB password: 3 giá trị khác nhau

Nếu **không** có Helm, bạn có 3 cách:

**Cách 1 — Copy YAML 3 lần**:
```
myapp/
  dev/
    deployment.yaml      ← replica: 1, image :latest, ...
    service.yaml
    ingress.yaml
  staging/
    deployment.yaml      ← replica: 2, image :rc-123, ...
    ...
  prod/
    deployment.yaml      ← replica: 5, image :v1.2.3, ...
    ...
```

Đổi 1 field (ví dụ `imagePullPolicy`) → phải sửa 3 lần. Quên 1 chỗ → inconsistent. Code review nhìn 3 file khác nhau không biết đâu là khác biệt thật, đâu là typo.

**Cách 2 — kustomize** (K8s built-in):
```
base/
  deployment.yaml        ← chung
overlays/
  dev/ kustomization.yaml       ← patch "replicas: 1"
  prod/ kustomization.yaml      ← patch "replicas: 5"
```

Tốt hơn. Nhưng kustomize chỉ **patch YAML**, không có **logic** (if/else, loop). Không có versioning. Không share chart giữa team được dễ.

**Cách 3 — Helm**:
```
myapp/
  Chart.yaml             ← metadata
  values.yaml            ← default values
  values-dev.yaml        ← override cho dev
  values-prod.yaml       ← override cho prod
  templates/
    deployment.yaml      ← có {{ .Values.replicaCount }}
    service.yaml
    ingress.yaml
```

Install:
```bash
helm install myapp-dev ./myapp -f values-dev.yaml
helm install myapp-prod ./myapp -f values-prod.yaml --namespace prod
```

Logic có (if-else, loop). Versioning có (Chart.yaml bump version). Share được qua repo. Rollback 1 lệnh.

**Vì vậy** — 99% team K8s production dùng Helm (hoặc công cụ tương tự như Kustomize+ArgoCD). Bạn **sẽ gặp Helm** ở công ty.

## 🎬 Scenario — "Deploy monitoring stack trong 5 phút"

**WHO**: Bạn, DevOps mới join team Supermomos.
**WHAT**: Sếp bảo "deploy Prometheus + Grafana lên staging cluster cho team dev xem metrics".
**WHEN**: Sáng thứ Hai, 2 tiếng trước standup.

**Không có Helm**: bạn mở Prometheus docs, copy ~30 file YAML (Deployment, Service, ConfigMap, RBAC, PVC, Ingress…), sửa namespace, sửa image tag, tạo Secret cho Grafana admin… 4 tiếng chưa chắc xong.

**Có Helm**:
```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm install prom prometheus-community/kube-prometheus-stack \
  --namespace monitoring --create-namespace \
  --set grafana.adminPassword=changeme
```

**3 phút**. Cả stack (Prometheus, Grafana, Alertmanager, node-exporter, kube-state-metrics, 50+ dashboard mẫu) chạy. Đi họp đúng giờ.

Đó là lý do bạn học Helm.

## 📥 Cài Helm

```bash
# macOS
brew install helm

# Linux
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash

# Verify
helm version
# version.BuildInfo{Version:"v3.14.x", ...}
```

Helm là **client-only** (Helm 3) — không cần cài gì server-side trong cluster. `helm` nói chuyện trực tiếp với K8s API (dùng chung `~/.kube/config` với `kubectl`).

> [!NOTE]
> **Helm 2 vs Helm 3**: Helm 2 có "Tiller" (agent server-side cần cluster-admin — nguy hiểm). Helm 3 bỏ Tiller. Nếu đọc tutorial cũ nhắc `helm init` / `tiller` → **ignore**, outdated.

## 🧭 3 khái niệm cốt lõi

```mermaid
flowchart LR
    Repo[(Repository<br/>cuốn sách công thức)] -->|helm install| Chart[Chart<br/>công thức có biến số]
    Values[values.yaml<br/>khẩu vị bạn chọn] --> Chart
    Chart -->|render template| Rendered[YAML đã render:<br/>Deployment, Service, ...]
    Rendered -->|kubectl apply ngầm| Cluster[K8s Cluster]
    Cluster -.-> Release[Release<br/>1 lần nấu cụ thể<br/>revision 1, 2, 3...]

    style Repo fill:#d1ecf1,stroke:#0c5460,color:#000
    style Chart fill:#fff3cd,stroke:#856404,color:#000
    style Values fill:#fff3cd,stroke:#856404,color:#000
    style Rendered fill:#e2e3e5,stroke:#383d41,color:#000
    style Cluster fill:#d4edda,stroke:#155724,color:#000
    style Release fill:#d4edda,stroke:#155724,color:#000
```

### Chart — package template

Thư mục có cấu trúc:
```
mychart/
├── Chart.yaml         # metadata: name, version, appVersion, description
├── values.yaml        # giá trị MẶC ĐỊNH cho template
├── templates/         # YAML templates (Go template syntax)
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── _helpers.tpl   # helper templates (dùng lại)
│   └── NOTES.txt      # text in sau khi install xong
├── charts/            # subcharts (chart khác dùng như dependency)
└── .helmignore        # file ignore khi package
```

### Release — 1 instance của chart đã cài

1 chart có thể cài **nhiều lần** với tên khác nhau = nhiều release:

```bash
helm install myapp-dev ./mychart --namespace dev
helm install myapp-prod ./mychart --namespace prod
# → 2 release, dùng chung chart nhưng values khác
```

Mỗi release có:
- **Name**: `myapp-dev`
- **Namespace**: `dev`
- **Revision**: số bản deploy (1, 2, 3...). Upgrade → revision++.
- **Status**: `deployed`, `pending-upgrade`, `failed`...

### Repository — kho chart

```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo add stefanprodan https://stefanprodan.github.io/podinfo
helm repo update                         # refresh index
helm repo list                           # xem repo đã add
helm search repo nginx                   # search trong các repo đã add
helm search hub wordpress                # search Artifact Hub (central hub)
```

Repo có thể là:
- HTTP server (truyền thống)
- **OCI registry** (chuẩn mới, lưu chart trong Docker registry): `oci://registry-1.docker.io/bitnamicharts/nginx`

## 🚀 Lệnh Helm thiết yếu

```bash
# Install
helm install <release-name> <chart> [flags]
helm install my-nginx bitnami/nginx
helm install my-nginx bitnami/nginx --set replicaCount=3
helm install my-nginx bitnami/nginx -f my-values.yaml
helm install my-nginx bitnami/nginx --version 15.4.4 --namespace web --create-namespace

# List
helm list                                 # release ở namespace hiện tại
helm list -A                              # all namespaces
helm list --all                           # kể cả failed, uninstalled

# Status
helm status my-nginx                      # trạng thái release
helm get values my-nginx                  # values đang dùng
helm get manifest my-nginx                # YAML đã render + apply
helm history my-nginx                     # lịch sử revision

# Upgrade
helm upgrade my-nginx bitnami/nginx --set replicaCount=5
helm upgrade --install my-nginx bitnami/nginx  # install nếu chưa có, upgrade nếu có
helm upgrade my-nginx bitnami/nginx --atomic --timeout 2m

# Rollback
helm rollback my-nginx                    # về revision trước
helm rollback my-nginx 3                  # về revision số 3

# Uninstall
helm uninstall my-nginx                   # xoá release (giữ PVC mặc định)
helm uninstall my-nginx --keep-history    # giữ lịch sử revision
```

### Flag quan trọng cần nhớ

| Flag | Dùng cho | Giải thích |
| --- | --- | --- |
| `--dry-run` | install/upgrade | Render + validate, không apply thật |
| `--debug` | install/upgrade | In YAML đã render ra terminal |
| `--atomic` | install/upgrade | **Rollback auto nếu fail**. Khuyên dùng prod. |
| `--wait` | install/upgrade | Chờ tất cả resource ready (healthy) mới return |
| `--timeout 5m` | install/upgrade | Giới hạn thời gian chờ (mặc định 5m) |
| `--create-namespace` | install | Tạo namespace nếu chưa có |
| `--version 1.2.3` | install/upgrade | Pin version chart (không dùng latest) |
| `--set key=value` | install/upgrade | Override 1 value inline |
| `-f values.yaml` | install/upgrade | Override nhiều value từ file |
| `--reuse-values` | upgrade | Dùng lại values lần trước + override delta |

> [!TIP]
> **Rule prod**: `helm upgrade --install --atomic --wait --timeout 5m`. `--install` cho idempotent (CI chạy nhiều lần OK), `--atomic` tự rollback nếu fail, `--wait` chờ ready (phát hiện lỗi sớm), `--timeout` tránh treo CI.

## 🎨 Template syntax — Go template cốt lõi

### Reference values

```yaml
# values.yaml
replicaCount: 3
image:
  repository: nginx
  tag: alpine
```

```yaml
# templates/deployment.yaml
apiVersion: apps/v1
kind: Deployment
spec:
  replicas: {{ .Values.replicaCount }}           # → 3
  template:
    spec:
      containers:
      - image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
        # → "nginx:alpine"
```

`.Values.foo.bar` = đọc `foo.bar` từ values.yaml. Nếu không có → render ra `<no value>` (thường xấu). Dùng default: `{{ .Values.foo | default "fallback" }}`.

### Conditional

```yaml
{{- if .Values.ingress.enabled }}
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: {{ .Release.Name }}
spec:
  rules:
  - host: {{ .Values.ingress.host }}
{{- end }}
```

`{{- ` (dash sau) = **xoá whitespace trước**. `{{ -}}` = xoá sau. Dùng để YAML output không bị dư dòng trống.

### Loop

```yaml
# values.yaml
env:
  - name: LOG_LEVEL
    value: info
  - name: DB_HOST
    value: postgres
```

```yaml
# templates/deployment.yaml
        env:
        {{- range .Values.env }}
        - name: {{ .name }}
          value: {{ .value | quote }}
        {{- end }}
```

Render thành:
```yaml
        env:
        - name: LOG_LEVEL
          value: "info"
        - name: DB_HOST
          value: "postgres"
```

`| quote` = wrap giá trị trong `""` (cần cho string trong YAML).

### Built-in objects

```yaml
{{ .Release.Name }}         # tên release (do user đặt khi helm install)
{{ .Release.Namespace }}    # namespace release
{{ .Release.Revision }}     # số revision hiện tại
{{ .Chart.Name }}           # tên chart (từ Chart.yaml)
{{ .Chart.Version }}        # version chart
{{ .Chart.AppVersion }}     # version app (khác chart version)
{{ .Files.Get "config.ini" }}   # đọc file trong chart dir
```

### Helper templates (`_helpers.tpl`)

Để tránh lặp:

```yaml
# templates/_helpers.tpl
{{- define "mychart.fullname" -}}
{{- printf "%s-%s" .Release.Name .Chart.Name | trunc 63 | trimSuffix "-" -}}
{{- end -}}

{{- define "mychart.labels" -}}
app.kubernetes.io/name: {{ .Chart.Name }}
app.kubernetes.io/instance: {{ .Release.Name }}
app.kubernetes.io/managed-by: {{ .Release.Service }}
{{- end -}}
```

Dùng:
```yaml
# templates/deployment.yaml
metadata:
  name: {{ include "mychart.fullname" . }}
  labels:
    {{- include "mychart.labels" . | nindent 4 }}
```

`include` = gọi helper. `| nindent 4` = thêm newline + indent 4 spaces (vì helper trả nhiều dòng).

### Debug template

```bash
helm template my-nginx ./mychart                   # render ra stdout, KHÔNG install
helm template my-nginx ./mychart -f values-prod.yaml
helm install my-nginx ./mychart --dry-run --debug  # dry-run + in YAML + validate
helm lint ./mychart                                # kiểm syntax chart
```

> [!IMPORTANT]
> `helm template` là bạn thân khi debug. Template sai → `helm install` fail với error dài khó hiểu. `helm template` in YAML render được (hoặc stop ở typo chính xác) → dễ fix hơn.

## 🥇 Bitnami charts — pros vs cons

Bitnami (VMware) maintain ~100+ chart cho mọi app phổ biến (MySQL, Postgres, Redis, Kafka, WordPress…). **Pros**:
- Maintained kỹ, cập nhật security nhanh.
- Có ngay mọi config bạn nghĩ tới (resource, HA, backup, TLS, metrics).
- Documentation tốt.

**Cons**:
- **Nặng, opinionated**. Postgres chart có 50+ values — đọc 1 tiếng để hiểu. Nếu chỉ cần Postgres đơn giản → overkill.
- Image Bitnami (không phải official). Security team nhiều công ty cấm (chỉ cho pull từ registry nội bộ).
- Từ 2025 Bitnami chuyển sang mô hình pay-for-stable — một số chart free bị outdated.

**Khi nào dùng**: prod cần config đa dạng, team có kinh nghiệm đọc Bitnami values.

**Khi nào tránh**: lab, dev, hoặc cần image từ upstream (ví dụ `postgres:16` official chứ không `bitnami/postgresql`).

> [!NOTE]
> **Alternative charts**:
> - [stefanprodan/podinfo](https://github.com/stefanprodan/podinfo) — chart nhỏ, demo tốt cho học.
> - [prometheus-community/kube-prometheus-stack](https://github.com/prometheus-community/helm-charts) — stack monitoring chuẩn.
> - **Official charts** từ project (ingress-nginx, cert-manager, external-dns) — thường lightweight, maintain bởi upstream.

## 🔁 Rollback — khi upgrade làm chết prod

```bash
# Xem lịch sử
helm history my-app
# REVISION  UPDATED           STATUS      CHART         DESCRIPTION
# 1         2026-12-13 09:00  superseded  my-app-1.0.0  Install complete
# 2         2026-12-13 10:00  superseded  my-app-1.1.0  Upgrade complete
# 3         2026-12-13 11:00  deployed    my-app-1.2.0  Upgrade complete       ← current

# Rollback về revision trước (2)
helm rollback my-app
# Rollback was a success! Happy Helming!

# Rollback về revision cụ thể
helm rollback my-app 1

# Xem lại
helm history my-app
# ...
# 4         2026-12-13 11:30  deployed    my-app-1.1.0  Rollback to 2     ← rollback cũng là 1 revision
```

**Rollback KHÔNG xoá revision cũ** — tạo revision mới với state cũ. Có thể rollback "forward" lại.

> [!CAUTION]
> **Rollback không khôi phục được data**. Nếu upgrade chạy migration DB (ALTER TABLE, DROP COLUMN) → rollback template về cũ nhưng DB schema đã đổi → app cũ không chạy được với DB mới. **Luôn forward-compatible migration** (thêm cột nullable, đổi code dần, mới drop cột cũ sau 2 release).

## 🏗 Viết chart của bạn

### Scaffold

```bash
helm create mychart
```

Tạo cấu trúc chuẩn, có sẵn mẫu Deployment, Service, Ingress, HPA, ServiceAccount, tests... (opinionated — nhiều template dư).

### Bỏ bớt, giữ cốt lõi

Xoá những file bạn không cần: `hpa.yaml`, `serviceaccount.yaml`, `ingress.yaml`, `tests/`. Giữ:
- `Chart.yaml`
- `values.yaml`
- `templates/deployment.yaml`
- `templates/service.yaml`
- `templates/_helpers.tpl`
- `templates/NOTES.txt`

### `helm lint`

```bash
helm lint mychart
# ==> Linting mychart
# [INFO] Chart.yaml: icon is recommended
# 1 chart(s) linted, 0 chart(s) failed
```

Lint check syntax + best practice. Fix warnings trước khi share.

### `helm package`

```bash
helm package mychart
# Successfully packaged chart and saved it to: mychart-0.1.0.tgz
```

Tạo file `.tgz` (OCI artifact). Có thể push lên repo:
```bash
helm registry login registry.example.com
helm push mychart-0.1.0.tgz oci://registry.example.com/charts
```

## 🧪 Lab chaos — "Deploy podinfo, break template, rollback outage"

### Setup

```bash
kubectl create namespace lab10
kubectl config set-context --current --namespace=lab10
```

### Act 1 — Cài podinfo từ repo

```bash
helm repo add podinfo https://stefanprodan.github.io/podinfo
helm repo update

helm install my-podinfo podinfo/podinfo \
  --set replicaCount=2 \
  --set ui.message="Hello from lab10"
# NAME: my-podinfo
# LAST DEPLOYED: ...
# NAMESPACE: lab10
# STATUS: deployed
# REVISION: 1

kubectl get pods
# my-podinfo-xxx   1/1   Running   0   20s
# my-podinfo-yyy   1/1   Running   0   20s

kubectl port-forward svc/my-podinfo 9898:9898
# Mở http://localhost:9898 → thấy "Hello from lab10"
```

Verify qua helm:
```bash
helm list
# NAME          NAMESPACE  REVISION  STATUS    CHART          APP VERSION
# my-podinfo    lab10      1         deployed  podinfo-6.5.x  6.5.x

helm get values my-podinfo
# USER-SUPPLIED VALUES:
# replicaCount: 2
# ui:
#   message: Hello from lab10
```

### Act 2 — Upgrade scale, thấy rolling update

```bash
helm upgrade my-podinfo podinfo/podinfo \
  --set replicaCount=5 \
  --reuse-values         # giữ message từ lần trước
# REVISION: 2

kubectl get pods -w
# thấy 3 Pod mới được tạo, tổng 5
```

```bash
helm history my-podinfo
# REVISION  STATUS      DESCRIPTION
# 1         superseded  Install complete
# 2         deployed    Upgrade complete
```

### Act 3 — Viết chart của bạn (nginx + Service)

```bash
cd /tmp
helm create mynginx
cd mynginx

# Xoá template dư
rm -rf templates/tests templates/hpa.yaml templates/ingress.yaml templates/serviceaccount.yaml

# Edit values.yaml đơn giản
cat > values.yaml <<'EOF'
replicaCount: 2
image:
  repository: nginx
  tag: alpine
  pullPolicy: IfNotPresent
service:
  type: ClusterIP
  port: 80
EOF
```

Edit `templates/deployment.yaml` cho gọn:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ include "mynginx.fullname" . }}       # dùng helper từ _helpers.tpl
  labels:
    {{- include "mynginx.labels" . | nindent 4 }}
spec:
  replicas: {{ .Values.replicaCount }}           # số bản = values.replicaCount
  selector:
    matchLabels:
      {{- include "mynginx.selectorLabels" . | nindent 6 }}
  template:
    metadata:
      labels:
        {{- include "mynginx.selectorLabels" . | nindent 8 }}
    spec:
      containers:
        - name: {{ .Chart.Name }}                # tên container = tên chart
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
          imagePullPolicy: {{ .Values.image.pullPolicy }}
          ports:
            - name: http
              containerPort: 80
              protocol: TCP
```

Render thử:
```bash
helm template test-release . | head -30
# in YAML đã render
```

Install:
```bash
cd /tmp
helm install my-web ./mynginx --namespace lab10
# STATUS: deployed

kubectl get pods -l app.kubernetes.io/instance=my-web
# my-web-mynginx-xxx   1/1   Running   0   10s
# my-web-mynginx-yyy   1/1   Running   0   10s
```

### Act 4 — Break template, dùng `helm template` debug

Edit `templates/deployment.yaml` cố ý typo (quên `{{- end }}`):
```yaml
      containers:
        - name: {{ .Chart.Name }}
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
          {{- if .Values.image.pullPolicy }}
          imagePullPolicy: {{ .Values.image.pullPolicy }}
          # QUÊN {{- end }} đóng if
          ports:
            - name: http
              containerPort: 80
```

```bash
helm template test ./mynginx
# Error: template: mynginx/templates/deployment.yaml:XX:YY: executing "mynginx/templates/deployment.yaml" at <...>: unexpected EOF
```

`helm template` chỉ chính xác dòng typo. Nếu không dùng `template`, chỉ `install` → sẽ fail với stack trace khó đọc hơn.

Fix: thêm `{{- end }}`:
```yaml
          {{- if .Values.image.pullPolicy }}
          imagePullPolicy: {{ .Values.image.pullPolicy }}
          {{- end }}
```

Test lại:
```bash
helm template test ./mynginx | grep imagePullPolicy
#           imagePullPolicy: IfNotPresent     ← OK
```

Upgrade thực sự:
```bash
helm upgrade my-web ./mynginx
# STATUS: deployed, REVISION: 2
```

### Act 5 — Upgrade gây outage, rollback

Cố ý break: sửa `templates/service.yaml` → selector không khớp Pod:
```yaml
apiVersion: v1
kind: Service
metadata:
  name: {{ include "mynginx.fullname" . }}
spec:
  type: {{ .Values.service.type }}
  ports:
    - port: {{ .Values.service.port }}
      targetPort: http
  selector:
    app: wrong-selector             # ← selector sai
```

Upgrade (không `--atomic`):
```bash
helm upgrade my-web ./mynginx
# STATUS: deployed
```

Verify "outage":
```bash
kubectl get endpoints my-web-mynginx
# NAME             ENDPOINTS   AGE
# my-web-mynginx   <none>      ...     ← OUTAGE: Service không có endpoint
```

Pod vẫn chạy, nhưng Service không route tới Pod nào → user 503.

Rollback:
```bash
helm history my-web
# REVISION  STATUS      DESCRIPTION
# 1         superseded  Install complete
# 2         superseded  Upgrade complete
# 3         deployed    Upgrade complete    ← broken

helm rollback my-web 2
# Rollback was a success! Happy Helming!

kubectl get endpoints my-web-mynginx
# NAME             ENDPOINTS                      AGE
# my-web-mynginx   10.244.0.10:80,10.244.0.11:80  ... ← OK lại
```

### Act 6 — `--atomic` tự rollback

Lặp lại break (sửa selector sai), nhưng install với `--atomic`:
```bash
helm upgrade my-web ./mynginx --atomic --timeout 1m
# Error: UPGRADE FAILED: ... (Helm tự rollback)
```

`--atomic` + `--wait` kết hợp: Helm chờ resource ready, nếu không ready trong `--timeout` → **tự rollback về revision trước**. Dùng flag này ở CI prod.

```bash
helm history my-web
# ... thấy rollback auto với description "Rolled back due to failure"
```

### Act 7 — Dọn

```bash
helm uninstall my-podinfo
helm uninstall my-web
kubectl delete namespace lab10
kubectl config set-context --current --namespace=default
```

### Tóm tắt lab

| Act | Việc | Bài học |
| :---: | --- | --- |
| 1 | Install chart từ repo | Helm = cài phần mềm phức tạp trong 1 lệnh |
| 2 | Upgrade thấy rolling | `helm upgrade` = tạo revision mới |
| 3 | Viết chart riêng | `helm create` + bỏ bớt template |
| 4 | Break template, `helm template` debug | Dùng `template` trước install |
| 5 | Upgrade gây outage, `helm rollback` | Revision cho phép rollback nhanh |
| 6 | `--atomic` tự rollback | Flag prod bắt buộc |
| 7 | Dọn | Clean namespace |

## ✅ Check — sẵn sàng cho Module 11?

- [ ] Giải thích được **Chart / Release / Repository** bằng analogy công thức/lần nấu/sách.
- [ ] Biết lệnh `helm install --install --atomic --wait --timeout 5m` (và vì sao từng flag).
- [ ] Đọc được Go template cơ bản: `{{ .Values.x }}`, `{{ if }}`, `{{ range }}`, `{{ include }}`.
- [ ] Dùng được `helm template` + `helm lint` để debug chart.
- [ ] Biết `helm rollback` + hiểu **DB migration không rollback cùng template** (pitfall).
- [ ] Phân biệt được Bitnami chart vs chart nhỏ (podinfo) — khi nào dùng cái gì.

## 📚 Đọc thêm

- [helm.sh](https://helm.sh/docs/) — docs chính thức.
- [Artifact Hub](https://artifacthub.io/) — search chart publicly.
- Book: *"Learning Helm"* (O'Reilly) — Matt Butcher (author Helm).
- [podinfo chart source](https://github.com/stefanprodan/podinfo/tree/master/charts/podinfo) — chart mẫu chuẩn, đọc học được template pattern thật.

---

**Tiếp theo:** [Module 11 — RBAC & ServiceAccount](11-rbac-va-serviceaccount.vi.md)
