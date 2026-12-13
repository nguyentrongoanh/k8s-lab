# 5. ConfigMap và Secret — tách cấu hình khỏi image

**Mục tiêu:** Sau module này, bạn **không còn hard-code** DB host / API key / log level vào image nữa. Bạn hiểu **tại sao** image phải giống nhau giữa dev/staging/prod — chỉ cấu hình khác. Bạn dùng được **ConfigMap** cho cấu hình công khai, **Secret** cho dữ liệu nhạy cảm, và biết 3 cách gắn chúng vào Pod (env var, volume mount, args). Cuối cùng, bạn biết Secret **không phải encrypt** mặc định — chỉ base64 — và tại sao điều đó quan trọng khi commit Git.

## 🤔 Các từ cần biết trước

| Từ | Nghĩa (plain language) |
| --- | --- |
| **Configuration** | Thông tin app cần để chạy đúng: DB host, feature flag, log level, URL dependency. |
| **Hard-code** | Viết thẳng giá trị vào source code hoặc image. Khó thay đổi. Mỗi env đổi = rebuild image. |
| **Environment variable** (env var) | Biến môi trường. App đọc qua `os.getenv("DB_HOST")`. Linux standard. |
| **ConfigMap** | Resource K8s lưu cấu hình **plain text**. Có thể chia sẻ cho nhiều Pod. |
| **Secret** | Resource K8s lưu dữ liệu **nhạy cảm**: password, API key, certificate. Base64-encoded, KHÔNG encrypted mặc định. |
| **base64** | Cách mã hoá nhị phân → text. KHÔNG phải mã hoá. Ai cũng decode được: `echo xxx \| base64 -d`. |
| **Mount** | Gắn 1 object (volume, configmap, secret) vào 1 đường dẫn trong container. App đọc như file bình thường. |
| **stringData** | Field trong Secret cho phép ghi plain text, K8s tự base64-encode khi apply. Thuận tay hơn. |
| **Reload** | App đọc lại cấu hình mà không restart process. Nginx, Prometheus có — nhiều app không. |
| **Rollout restart** | Lệnh K8s force recreate tất cả Pod trong Deployment, để chúng pickup ConfigMap/Secret mới. |
| **12-factor app** | Bộ 12 nguyên tắc cho app cloud-native. Nguyên tắc 3: "store config in environment". |

## 🔥 Vấn đề — image không nên biết nó đang chạy ở đâu

Bạn vừa build xong image `supermomos-api:1.2.0`. Deploy lên dev → OK. Deploy lên staging → fail vì DB host khác. Deploy lên prod → fail tiếp vì credential khác. Ba lần sửa `main.py` → build lại 3 image: `api:1.2.0-dev`, `api:1.2.0-staging`, `api:1.2.0-prod`.

**Vấn đề**: bạn đã phá vỡ một nguyên tắc quan trọng — **cùng 1 artifact chạy ở mọi env**. Nếu image dev và image prod khác nhau, bạn **không bao giờ** chắc được "cái mình test trên dev sẽ chạy đúng trên prod".

**🎬 Scenario — "DB connection string nằm trong image"**

**WHO**: Dev team Supermomos  
**WHAT**: Service `events-api` connect `postgres://admin:StaticPwd123@db.internal:5432/events`  
**WHEN**: Thứ Hai 10h sáng, security team audit code

Security lead đọc Git repo, tìm thấy `DATABASE_URL = "postgres://admin:StaticPwd123@..."` hard-code trong `config.py`. Ngồi xuống viết ticket P0:

> *"Password prod nằm plain text trong Git. Lịch sử Git không xoá được. Phải rotate password NGAY. Phải refactor code để đọc config từ env."*

Tốn 2 ngày refactor + rotate password + audit ai đã clone repo. Bài học: **config không bao giờ nằm trong image hoặc source code**.

> [!IMPORTANT]
> **Nguyên tắc 3 của 12-factor app**: **store config in the environment**. Image = artifact bất biến (dev build 1 lần, dùng khắp mọi env). Config = thứ **chỉ env mới biết** (DB URL khác giữa dev/staging/prod; API key dev ≠ prod).
>
> K8s cung cấp **2 resource** để làm việc này: ConfigMap (cho cấu hình thường) và Secret (cho data nhạy cảm).

## 🏢 Analogy — bảng thông báo công khai vs phong bì niêm phong

Tưởng tượng Supermomos office — toà nhà có nhiều phòng ban (các Pod trong Deployment).

> [!IMPORTANT]
> **ConfigMap = bảng thông báo công khai trong sảnh toà nhà**
>
> Trên bảng dán: "Tên công ty: Supermomos", "Giờ mở cửa: 9h-18h", "Wifi: office@2026", "Email support: help@supermomos.com". **Ai cũng đọc được** khi đi qua sảnh. Không có gì bí mật. Thay đổi? In tờ mới dán lên, hoặc gạch chữ cũ ghi chữ mới.
>
> **Secret = phong bì niêm phong giao tận tay**
>
> Phong bì dán tem "CONFIDENTIAL — FOR CFO ONLY". Chứa: lương, số tài khoản ngân hàng, API key SendGrid prod. Lễ tân **không mở** — chỉ giao đúng người. Dán tem xong rồi, không phải khoá két — nên về lý thuyết ai lấy được phong bì cũng xé ra đọc được (= base64 không phải encryption).
>
> Vì vậy: Secret "tốt hơn ConfigMap" một ít — nhưng **vẫn cần thêm lớp bảo vệ** (két sắt = encryption at rest trong etcd, hoặc gửi vào ngân hàng riêng = external secret manager).

Trong Pod, bạn khai báo: "lấy thông tin X từ bảng thông báo Y" hoặc "lấy phong bì Z giao cho tôi". K8s mang tới ngay khi Pod khởi động.

```mermaid
flowchart LR
    CM[ConfigMap<br/>app-config<br/>LOG_LEVEL=info<br/>DB_HOST=db.svc]
    SEC[Secret<br/>app-secret<br/>DB_PASS=***<br/>API_KEY=***]

    P1[Pod<br/>events-api v1]
    P2[Pod<br/>events-api v2]
    P3[Pod<br/>analytics-worker]

    CM -->|env hoặc mount| P1
    CM -->|env hoặc mount| P2
    CM -->|env hoặc mount| P3
    SEC -->|env hoặc mount| P1
    SEC -->|env hoặc mount| P2

    style CM fill:#d4edda,stroke:#155724,color:#000
    style SEC fill:#f8d7da,stroke:#721c24,color:#000
    style P1 fill:#d1ecf1,stroke:#0c5460,color:#000
    style P2 fill:#d1ecf1,stroke:#0c5460,color:#000
    style P3 fill:#d1ecf1,stroke:#0c5460,color:#000
```

Nhiều Pod có thể share **cùng 1** ConfigMap/Secret → đổi 1 chỗ, ảnh hưởng khắp nơi (nhưng cần biết "restart để nhận đổi" — sẽ nói ở dưới).

## 🗒 ConfigMap — 3 cách tạo

### Cách 1 — Literal (ngắn, dễ cho 1-2 key)

```bash
kubectl create configmap app-config \
  --from-literal=LOG_LEVEL=info \
  --from-literal=DB_HOST=postgres.default.svc.cluster.local \
  --from-literal=FEATURE_NEW_CHECKOUT=true
# configmap/app-config created
```

Giải thích từng flag:
- `create configmap app-config` = tạo ConfigMap tên `app-config`.
- `--from-literal=KEY=VALUE` = mỗi flag thêm 1 cặp key-value. Có thể lặp lại nhiều lần.

Check:

```bash
kubectl get configmap app-config -o yaml
# apiVersion: v1
# kind: ConfigMap
# metadata:
#   name: app-config
#   namespace: default
# data:
#   DB_HOST: postgres.default.svc.cluster.local
#   FEATURE_NEW_CHECKOUT: "true"
#   LOG_LEVEL: info
```

### Cách 2 — From file (cho config file dài)

```bash
# tạo file config nginx mẫu
cat > nginx.conf <<'EOF'
server {
  listen 80;
  server_name _;
  location / { return 200 'hello from configmap\n'; }
}
EOF

kubectl create configmap nginx-config --from-file=nginx.conf
# configmap/nginx-config created
```

Giải thích:
- `--from-file=nginx.conf` = đọc file `nginx.conf` local, tạo key `nginx.conf` trong ConfigMap, value = nội dung file.
- Có thể dùng `--from-file=./confdir/` để add cả thư mục.

Check:

```bash
kubectl get cm nginx-config -o yaml
# data:
#   nginx.conf: |
#     server {
#       listen 80;
#       ...
```

### Cách 3 — YAML manifest (recommend — version-controlled)

File `configmap.yaml`:

```yaml
apiVersion: v1                    # API core version, luôn v1 cho ConfigMap
kind: ConfigMap                   # loại resource
metadata:
  name: app-config                # tên, Pod sẽ reference bằng tên này
  namespace: default              # namespace. Pod phải cùng namespace để dùng
data:                             # section chứa cấu hình plain text
  LOG_LEVEL: "info"               # key-value đơn giản (dùng làm env)
  DB_HOST: "postgres.default.svc" # key-value
  app.properties: |               # | = block scalar, giữ newline → dùng làm file mount
    retry.count=3
    retry.delay=500ms
    feature.checkout.v2=true
```

Apply:

```bash
kubectl apply -f configmap.yaml
# configmap/app-config configured
```

> [!TIP]
> Dùng YAML manifest cho mọi thứ **vào production**. `--from-literal` tiện khi quick test nhưng không version-controlled. Đổi config 1 tháng sau bạn sẽ quên gõ flag gì.

## 🔐 Secret — giống ConfigMap nhưng "có tem"

### Secret types — có vài loại chuẩn

| Type | Dùng cho | Ghi chú |
|---|---|---|
| `Opaque` (default) | Password, API key, token tự do | Dùng nhiều nhất |
| `kubernetes.io/tls` | Cert + private key cho HTTPS | Ingress TLS termination |
| `kubernetes.io/dockerconfigjson` | Credential pull image private registry | Khi kéo image private |
| `kubernetes.io/basic-auth` | Username + password cho HTTP basic auth | Ít dùng |
| `kubernetes.io/ssh-auth` | SSH private key | CI/CD pull git private |

### Tạo Secret Opaque

```bash
kubectl create secret generic app-secret \
  --from-literal=DB_PASS='S3cretP@ss' \
  --from-literal=API_KEY='sk-abc123xyz'
# secret/app-secret created
```

Giải thích:
- `secret generic` = type `Opaque` (default cho `generic`). Linh hoạt nhất.
- `--from-literal=KEY=VALUE` = giống ConfigMap, nhưng K8s **tự base64-encode** value.

Verify:

```bash
kubectl get secret app-secret -o yaml
# apiVersion: v1
# kind: Secret
# metadata:
#   name: app-secret
# type: Opaque
# data:
#   API_KEY: c2stYWJjMTIzeHl6         ← base64 của sk-abc123xyz
#   DB_PASS: UzNjcmV0UEBzcw==         ← base64 của S3cretP@ss
```

> [!WARNING]
> **base64 KHÔNG phải encryption**. Ai có `kubectl get secret -o yaml` quyền (hoặc đọc được etcd backup, hoặc lấy được Git repo có file Secret commit vào) đều decode được 1 lệnh:
>
> ```bash
> echo "UzNjcmV0UEBzcw==" | base64 -d
> # S3cretP@ss
> ```
>
> Base64 chỉ để **đóng gói binary safe trong YAML** (vì YAML text, không chịu được ký tự null). KHÔNG phải để bảo mật.

### Tạo Secret TLS

```bash
kubectl create secret tls app-tls \
  --cert=./server.crt \
  --key=./server.key
# secret/app-tls created
```

Giải thích:
- `secret tls` = type `kubernetes.io/tls`. K8s check: phải có đúng 2 key `tls.crt` và `tls.key`.
- `--cert` + `--key` = đường dẫn file cert + private key trên máy bạn.

Dùng ở [Module 07 — Ingress](07-ingress.vi.md) khi cần HTTPS.

### Tạo Secret dockerconfigjson (pull image private)

```bash
kubectl create secret docker-registry regcred \
  --docker-server=ghcr.io \
  --docker-username=ngtrongoanh \
  --docker-password='ghp_xxxxxx' \
  --docker-email=team@supermomos.com
# secret/regcred created
```

Giải thích:
- `secret docker-registry` = type `kubernetes.io/dockerconfigjson`.
- Pod reference bằng `spec.imagePullSecrets: [{name: regcred}]`.

### YAML manifest cho Secret — dùng `stringData` cho đỡ phải base64 tay

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: app-secret
type: Opaque                      # type phổ biến nhất
stringData:                       # K8s TỰ base64-encode khi apply
  DB_PASS: "S3cretP@ss"           # viết plain text, thoải mái
  API_KEY: "sk-abc123xyz"
# data: {}                        # nếu bạn đã có sẵn chuỗi base64, dùng data: thay stringData:
```

> [!TIP]
> **Luôn dùng `stringData`** khi viết YAML tay. Dùng `data:` chỉ khi bạn có sẵn chuỗi base64 từ nguồn khác. Sau khi apply, `kubectl get secret -o yaml` sẽ chỉ hiện `data:` (base64) — K8s convert.

Apply:

```bash
kubectl apply -f secret.yaml
# secret/app-secret configured

# muốn xem plain value:
kubectl get secret app-secret -o jsonpath='{.data.DB_PASS}' | base64 -d
# S3cretP@ss
```

## 🔌 3 cách consume ConfigMap/Secret trong Pod

Cả ConfigMap lẫn Secret có **3 kiểu gắn** vào Pod. Cùng YAML pattern.

### Cách A — As environment variables

#### A1. `envFrom` — bulk import toàn bộ keys

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: events-api
spec:
  replicas: 2
  selector:
    matchLabels: {app: events-api}
  template:
    metadata:
      labels: {app: events-api}
    spec:
      containers:
      - name: api
        image: supermomos/events-api:1.2.0
        envFrom:                       # bulk-import tất cả key của 1 nguồn
        - configMapRef:
            name: app-config           # tất cả key trong configmap app-config → env var
        - secretRef:
            name: app-secret           # tất cả key trong secret app-secret → env var
```

Khi Pod start, container thấy `LOG_LEVEL=info`, `DB_HOST=postgres...`, `DB_PASS=S3cretP@ss`, `API_KEY=sk-...` như env var bình thường. App gọi `os.getenv("DB_HOST")`.

#### A2. `env.valueFrom` — pick từng key, có thể rename

```yaml
        env:                           # khai báo env var từng cái
        - name: DATABASE_URL           # tên env trong container
          valueFrom:
            configMapKeyRef:
              name: app-config         # lấy từ configmap này
              key: DB_HOST             # lấy key này
        - name: DB_PASSWORD
          valueFrom:
            secretKeyRef:
              name: app-secret         # lấy từ secret này
              key: DB_PASS             # key trong secret (rename khi gắn vào container)
```

Dùng khi muốn rename hoặc chỉ lấy vài key, không phải tất cả.

### Cách B — As volume mount (file trong folder)

```yaml
      containers:
      - name: api
        image: supermomos/events-api:1.2.0
        volumeMounts:
        - name: config-vol             # tham chiếu volume bên dưới
          mountPath: /etc/config       # thư mục trong container
          readOnly: true               # tốt practice — app không ghi được config
        - name: secret-vol
          mountPath: /etc/secret
          readOnly: true
      volumes:
      - name: config-vol
        configMap:
          name: app-config             # mỗi key của ConfigMap = 1 file trong /etc/config
      - name: secret-vol
        secret:
          secretName: app-secret       # Secret dùng key `secretName`, không `name`
          defaultMode: 0400            # permission file 0400 (chỉ owner read) — chuẩn cho secret
```

Trong container:

```bash
ls /etc/config
# DB_HOST  LOG_LEVEL  app.properties

cat /etc/config/DB_HOST
# postgres.default.svc

cat /etc/secret/DB_PASS
# S3cretP@ss         (plain, K8s tự decode base64 khi mount)
```

App đọc file — ví dụ nginx: `include /etc/config/nginx.conf;`. Prometheus: `--config.file=/etc/config/prometheus.yml`.

### Cách C — As command/args

```yaml
        env:
        - name: CONFIG_PATH            # env var set từ configmap
          valueFrom:
            configMapKeyRef:
              name: app-config
              key: CONFIG_PATH
        args:
        - "--config=$(CONFIG_PATH)"    # tham chiếu env var trong args. $(NAME) syntax.
        - "--port=8080"
```

Dùng khi binary nhận flag command line (nginx, redis, custom tool).

## 📊 Env var vs Volume mount — chọn thế nào?

| | Env var | Volume mount |
|---|---|---|
| **Khi Pod start** | Set 1 lần khi khởi | File mount 1 lần khi khởi |
| **Khi ConfigMap đổi** | **KHÔNG tự đổi** — phải restart Pod | **File tự đổi** sau vài giây (symlink K8s swap) |
| **App dynamic reload** | Không — app phải restart để pickup | Có — nếu app watch file (nginx, prometheus reload trên SIGHUP hoặc tự watch) |
| **Phù hợp** | Config đơn giản (host, flag, level) | Config file dài (nginx.conf, prometheus.yml), certificate, nhiều key |
| **Debug** | `env \| grep` trong container | `cat /etc/config/...` |

> [!IMPORTANT]
> **Nhớ**: ConfigMap/Secret **đổi**, Pod đã chạy **không tự pickup qua env var**. Phải `kubectl rollout restart deployment/<name>` để force recreate Pod. Nếu mount qua volume, app watch file được thì OK.

## 🚨 Pitfall — "đổi ConfigMap mà app vẫn hành xử cũ"

**🎬 Scenario — "Tắt feature flag khẩn cấp, Pod vẫn chạy feature"**

**WHO**: On-call engineer Supermomos  
**WHAT**: Feature `FEATURE_NEW_CHECKOUT=true` gây lỗi order, cần tắt ngay  
**WHEN**: Thứ Bảy 10h tối, Black Friday traffic cao

On-call thấy alert error rate tăng 15%. Mở ConfigMap, patch `FEATURE_NEW_CHECKOUT=false`. Chờ 5 phút, tail log — vẫn thấy code path `new_checkout` chạy. Panic. Gọi tech lead. Tech lead hỏi: *"bạn có `rollout restart` chưa?"*. On-call: *"...chưa."*. Chạy lệnh, 2 phút sau Pod mới pickup `false`. Order bình thường trở lại. Tổng downtime: 25 phút (10 phút điều tra thêm vì không biết bẫy này).

Đây là bẫy phổ biến nhất. Bạn:

1. `kubectl edit configmap app-config` → đổi `LOG_LEVEL` từ `info` thành `debug`.
2. Đợi 10 phút, tail log Pod → vẫn `info`.
3. Hoảng, nghĩ ConfigMap không apply.

**Thực tế**: ConfigMap đã apply (`kubectl get cm app-config -o yaml` sẽ thấy `debug`). Nhưng Pod đã **đọc env var 1 lần** lúc khởi động — giờ process trong Pod không nhìn lại ConfigMap nữa. Giống bạn in bảng thông báo, phát cho nhân viên lúc 8h sáng; 10h bạn đổi bảng — nhân viên đã cầm bản in cũ trong túi, không quay lại xem bảng.

**Fix**: force restart Deployment:

```bash
kubectl rollout restart deployment/events-api
# deployment.apps/events-api restarted
```

K8s sẽ rolling-replace từng Pod — Pod mới pickup ConfigMap/Secret mới. Rolling update → zero downtime.

> [!TIP]
> Có controller **Reloader** (open-source, github.com/stakater/Reloader) tự watch ConfigMap/Secret → tự `rollout restart` Deployment nào reference chúng. Nếu team hay đổi config, cài Reloader đỡ quên.

## 🛡 Secret best practices — đọc kỹ

### 1. Encryption at rest (etcd encryption)

Mặc định etcd (database lưu mọi K8s resource) lưu Secret **chỉ base64**. Attacker access etcd backup = thấy hết password. Cluster admin bật **EncryptionConfiguration** → K8s tự encrypt Secret trước khi ghi etcd.

Trên OrbStack: không bật. Trên managed K8s (EKS, GKE, AKS): thường tự bật. Hỏi cluster admin.

### 2. External secret manager

Nghiêm túc hơn: KHÔNG lưu Secret trong K8s. Lưu ở ngoài (AWS Secrets Manager, HashiCorp Vault, GCP Secret Manager). Trong cluster cài **External Secrets Operator (ESO)** → ESO tự sync từ manager → tạo K8s Secret để Pod consume.

Lợi ích: rotation 1 chỗ (trong manager), audit log centralised, Secret không nằm trong Git/etcd dưới dạng plain.

### 3. Đừng commit Secret YAML có real value vào Git

File `secret.yaml` với `stringData.DB_PASS: "S3cretP@ss"` commit lên GitHub = **leak**. Lịch sử Git không xoá được dễ.

**Giải pháp**:
- **Sealed Secrets** (Bitnami): bạn encrypt Secret → file `SealedSecret` an toàn commit. Chỉ controller trong cluster decrypt được.
- **SOPS** (Mozilla): encrypt Secret với PGP/age/KMS → commit file encrypted, CI decrypt khi apply.
- **ExternalSecrets** (đã nói ở #2) — chỉ commit reference, không commit value.

### 4. Rotation strategy

Secret không nên sống mãi. Password database, API key — rotate định kỳ (3-6 tháng). Khi rotate:

1. Update giá trị mới trong Secret (hoặc external manager).
2. `kubectl rollout restart` các Deployment dùng Secret đó.
3. Verify app connect được.
4. Deactivate credential cũ trên hệ thống nguồn (DB, API provider).

Reloader controller + External Secrets Operator = automation gần toàn phần cho rotation.

## 🧪 Lab chaos — "4 pha gãy, 4 pha hiểu"

Bối cảnh: Bạn là QA Supermomos, deploy service demo `voting-api` lên K8s. 4 pha, mỗi pha gãy một kiểu, bạn chẩn đoán và fix.

### Setup

```bash
mkdir -p ~/k8s-lab-05 && cd ~/k8s-lab-05
kubectl create namespace lab05
kubectl config set-context --current --namespace=lab05
```

Giải thích:
- Tạo namespace `lab05` để tách. Khi dọn chỉ cần `kubectl delete ns lab05`.
- `set-context --current --namespace` = mọi lệnh sau default chạy trong `lab05` → không cần `-n lab05` hàng lệnh.

Tạo `configmap.yaml`:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  LOG_LEVEL: "info"                 # key env var
  APP_NAME: "voting-api"            # key env var
  nginx.conf: |                     # key dùng làm file (block scalar giữ newline)
    server {
      listen 80;
      location / { return 200 'env=dev log=info\n'; }
    }
```

Tạo `secret.yaml` — **cố ý sai**:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: app-secret
type: Opaque
data:                                # SAI: dùng data: mà quên base64
  API_KEY: "sk-plain-key-oops"       # chuỗi này không phải base64 hợp lệ
```

Tạo `deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: voting-api
spec:
  replicas: 2
  selector:
    matchLabels: {app: voting-api}
  template:
    metadata:
      labels: {app: voting-api}
    spec:
      containers:
      - name: web
        image: nginx:alpine
        ports:
        - containerPort: 80
        envFrom:                     # bulk import toàn bộ configmap làm env
        - configMapRef:
            name: app-config
        - secretRef:
            name: app-secret
        volumeMounts:
        - name: nginx-conf-vol
          mountPath: /etc/nginx/conf.d
      volumes:
      - name: nginx-conf-vol
        configMap:
          name: app-config
          items:
          - key: nginx.conf          # lấy key nginx.conf trong configmap
            path: default.conf       # ghi ra file /etc/nginx/conf.d/default.conf
```

### Act 1 — "Deploy xong, Secret báo lỗi `data[API_KEY]: invalid base64`"

Apply ConfigMap trước, sau đó Secret:

```bash
kubectl apply -f configmap.yaml
# configmap/app-config created

kubectl apply -f secret.yaml
# error: Secret in version "v1" cannot be handled as a Secret:
# illegal base64 data at input byte 0
```

🚑 **Cứu hỏa moment**: K8s báo lỗi. Field `data:` yêu cầu chuỗi base64 hợp lệ. "sk-plain-key-oops" không phải base64.

**Fix**: dùng `stringData` để K8s tự encode:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: app-secret
type: Opaque
stringData:                          # THAY vì data:
  API_KEY: "sk-plain-key-oops"
```

Apply lại:

```bash
kubectl apply -f secret.yaml
# secret/app-secret created

kubectl get secret app-secret -o yaml | head -10
# ...
# data:
#   API_KEY: c2stcGxhaW4ta2V5LW9vcHM=     ← K8s tự base64-encode

# verify decode:
kubectl get secret app-secret -o jsonpath='{.data.API_KEY}' | base64 -d
# sk-plain-key-oops
```

**Bài học Act 1**: `stringData` cho người, `data` cho máy (hoặc khi đã có chuỗi base64 từ nguồn khác).

### Act 2 — "Deploy OK, vào Pod thấy env đủ, đổi configmap mà Pod vẫn in giá trị cũ"

Deploy:

```bash
kubectl apply -f deployment.yaml
# deployment.apps/voting-api created

kubectl get pods
# NAME                          READY   STATUS    RESTARTS   AGE
# voting-api-7f8d5c-abc12       1/1     Running   0          15s
# voting-api-7f8d5c-xyz34       1/1     Running   0          15s
```

Kiểm tra env trong Pod:

```bash
POD=$(kubectl get pods -l app=voting-api -o jsonpath='{.items[0].metadata.name}')
kubectl exec $POD -- env | grep -E "LOG_LEVEL|APP_NAME|API_KEY"
# APP_NAME=voting-api
# LOG_LEVEL=info
# API_KEY=sk-plain-key-oops
```

Tốt — cả ConfigMap value lẫn Secret value đều vào env var. Giờ đổi log level:

```bash
kubectl patch configmap app-config --type=merge -p '{"data":{"LOG_LEVEL":"debug"}}'
# configmap/app-config patched

kubectl get cm app-config -o jsonpath='{.data.LOG_LEVEL}'
# debug                              ← ConfigMap đã đổi
```

Chờ 30 giây, check Pod:

```bash
kubectl exec $POD -- env | grep LOG_LEVEL
# LOG_LEVEL=info                     ← Pod vẫn thấy cũ!
```

🚑 **Cứu hỏa moment**: ConfigMap đã đổi nhưng Pod không pickup. Vì sao? Env var set **1 lần** lúc Pod khởi động — process trong Pod giữ cache riêng.

**Fix**: rollout restart.

```bash
kubectl rollout restart deployment/voting-api
# deployment.apps/voting-api restarted

kubectl rollout status deployment/voting-api
# deployment "voting-api" successfully rolled out

# check lại Pod MỚI:
POD=$(kubectl get pods -l app=voting-api -o jsonpath='{.items[0].metadata.name}')
kubectl exec $POD -- env | grep LOG_LEVEL
# LOG_LEVEL=debug                    ← pickup rồi
```

> [!NOTE]
> Rolling restart không gây downtime (nếu replicas >= 2 + có Service trước): K8s thay từng Pod một, giữ số replica đủ.

**Bài học Act 2**: env var **không hot-reload**. Phải `rollout restart`, hoặc dùng Reloader, hoặc chuyển sang volume mount nếu app đọc file.

### Act 3 — "Đổi nginx.conf trong ConfigMap, Pod tự reload không?"

Khác env, file mount **tự update** sau vài giây. Thử:

```bash
# edit configmap, đổi nội dung nginx.conf
kubectl edit configmap app-config
# (vào editor, sửa dòng return 200 'env=dev log=info\n' thành 'env=dev log=DEBUG\n')
```

Đợi 30 giây, verify file trong Pod đã đổi:

```bash
POD=$(kubectl get pods -l app=voting-api -o jsonpath='{.items[0].metadata.name}')
kubectl exec $POD -- cat /etc/nginx/conf.d/default.conf
# server {
#   listen 80;
#   location / { return 200 'env=dev log=DEBUG\n'; }
# }
```

File mount **đã đổi** (K8s có job trong kubelet sync lại mỗi ~1 phút). Nhưng curl vẫn trả giá trị cũ:

```bash
kubectl exec $POD -- curl -s localhost:80
# env=dev log=info                   ← nginx không tự reload!
```

🚑 **Cứu hỏa moment**: file mới nhưng nginx chưa reload config. Nginx cần signal `SIGHUP` hoặc restart. Gửi SIGHUP:

```bash
kubectl exec $POD -- nginx -s reload
# (không output = thành công)

kubectl exec $POD -- curl -s localhost:80
# env=dev log=DEBUG                  ← reloaded
```

**Bài học Act 3**: ConfigMap mount tự sync file, **nhưng app phải biết cách reload** (nginx cần SIGHUP; Prometheus có `--web.enable-lifecycle` → POST `/-/reload`; nhiều app custom dùng fsnotify watch file). Nếu app không reload được → vẫn phải `rollout restart`.

> [!TIP]
> Pattern production: sidecar container chạy `inotifywait` trên folder mount, detect change → gửi SIGHUP cho main container. Hoặc dùng Reloader (đổi hẳn Pod — đơn giản hơn).

### Act 4 — "Grep base64 trong Git repo thấy toàn Secret"

Thật sự xảy ra. Bạn commit cả thư mục lab lên Git:

```bash
cd ~/k8s-lab-05
git init -q
git add .
git commit -q -m "lab 05 secret demo"
```

Security lead chạy script scan:

```bash
git grep -l -E "[A-Za-z0-9+/]{20,}={0,2}"
# secret.yaml
```

Hoặc đơn giản hơn:

```bash
git log -p -- secret.yaml | grep -A1 stringData
#   stringData:
#     API_KEY: "sk-plain-key-oops"
```

🚑 **Cứu hỏa moment**: API key plain text trong Git. Lịch sử Git public → leaked. Dù xoá commit, fork/clone đã chạy khắp nơi.

**Fix đúng (cho thực tế, không làm trong lab)**:

1. **Rotate** API key ngay trên provider (GitHub, Stripe, …). Key cũ vô hiệu.
2. Dùng **Sealed Secrets** hoặc **SOPS** từ nay:

```bash
# Sealed Secrets: cài controller trong cluster, có kubeseal CLI local
brew install kubeseal

# encrypt secret trước khi commit:
kubeseal --format yaml < secret.yaml > sealed-secret.yaml
# sealed-secret.yaml có cipher text; CHỈ controller trong cluster decrypt được
# an toàn commit.
```

3. Hoặc dùng **External Secrets Operator** → chỉ commit reference, giá trị nằm Vault/AWS Secrets Manager.

Trong lab, xoá ngay:

```bash
cd ~/k8s-lab-05
rm -rf .git                          # xoá history local; nếu đã push, phải xoá repo remote + rotate
```

**Bài học Act 4**: Secret YAML plain **KHÔNG BAO GIỜ** commit Git. Base64 không che — ai cũng decode được. Dùng Sealed Secrets, SOPS, hoặc External Secrets.

### Act 5 — Dọn

```bash
kubectl delete namespace lab05
# namespace "lab05" deleted (sẽ xoá hết Deployment, ConfigMap, Secret, Pod bên trong)

kubectl config set-context --current --namespace=default
# quay về default
```

### Tóm tắt lab

| Act | Việc | Bài học |
| :---: | --- | --- |
| 1 | Secret YAML với `data: "plain"` → lỗi base64 | Dùng `stringData` |
| 2 | Đổi ConfigMap, env Pod không đổi | Env var cần `rollout restart` |
| 3 | Đổi file ConfigMap mount, file tự sync nhưng app không reload | App phải reload (nginx -s reload, Prometheus `/-/reload`) |
| 4 | Secret commit Git → leak | Dùng Sealed Secrets / SOPS / External Secrets |

## 📋 Bảng cheat — khi nào dùng cái gì

| Cần | Dùng |
|---|---|
| DB host, log level, feature flag | ConfigMap, env var |
| nginx.conf, prometheus.yml dài | ConfigMap, volume mount |
| Password, API key, token | Secret Opaque, env var hoặc volume mount readOnly |
| TLS cert cho Ingress | Secret `kubernetes.io/tls` |
| Pull image private registry | Secret `kubernetes.io/dockerconfigjson` + `imagePullSecrets` |
| Config đổi mà Pod phải pickup | `rollout restart` hoặc Reloader controller |
| Config đổi mà app support reload từ file | Volume mount + gửi signal reload |
| Commit cấu hình vào Git | OK cho ConfigMap; Secret → Sealed Secrets / SOPS |
| Rotation Secret định kỳ | External Secrets Operator + Vault/AWS SM |

## ✅ Check — sẵn sàng cho Module 06?

- [ ] Giải thích được **vì sao** image nên giống nhau giữa dev/staging/prod — chỉ config khác.
- [ ] Phân biệt ConfigMap và Secret — biết mỗi cái dùng cho gì, bằng analogy "bảng thông báo" vs "phong bì niêm phong".
- [ ] Biết Secret **KHÔNG phải encryption** mặc định — chỉ base64.
- [ ] Nhớ 3 cách consume: `envFrom`/`env.valueFrom`, `volumeMounts` + `volumes.configMap/secret`, `args` với `$(ENV)` syntax.
- [ ] Biết đổi ConfigMap không tự restart Pod — phải `kubectl rollout restart`.
- [ ] Biết KHÔNG commit Secret plain vào Git — dùng Sealed Secrets, SOPS, hoặc External Secrets.
- [ ] Viết được Secret YAML dùng `stringData` để khỏi base64 tay.

## 📚 Đọc thêm

- [Kubernetes.io — ConfigMaps](https://kubernetes.io/docs/concepts/configuration/configmap/) — doc chính thức.
- [Kubernetes.io — Secrets](https://kubernetes.io/docs/concepts/configuration/secret/) — doc chính thức + security caveats.
- [Sealed Secrets](https://github.com/bitnami-labs/sealed-secrets) — encrypt Secret để commit Git.
- [External Secrets Operator](https://external-secrets.io/) — sync từ Vault/AWS SM/GCP SM.
- [Reloader](https://github.com/stakater/Reloader) — auto rollout restart khi ConfigMap/Secret đổi.
- [12-factor app — Config](https://12factor.net/config) — vì sao config phải ở env.

---

**Tiếp theo:** [Module 06 — Volume và PersistentVolumeClaim](06-volume-va-pvc.vi.md)
