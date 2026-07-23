# Platform Config

GitOps repository quản lý các Kubernetes platform components qua **ArgoCD**, triển khai trên 3 môi trường: **dev**, **uat**, **prod** (EKS).

---

## Mục lục

- [Cấu trúc thư mục](#cấu-trúc-thư-mục)
- [Platform Components](#platform-components)
- [Cơ chế hoạt động](#cơ-chế-hoạt-động)
- [Quick Start](#quick-start)
- [Thêm một platform mới](#thêm-một-platform-mới)
- [Workflow thay đổi cấu hình](#workflow-thay-đổi-cấu-hình)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)

---

## Cấu trúc thư mục

```
platform-config/
├── platforms/                          # Helm charts cho từng platform component
│   ├── aws-loadbalancer-controller/    # AWS ALB/NLB Ingress Controller
│   ├── external-secrets/               # External Secrets Operator
│   ├── karpenter/                      # Karpenter node autoscaler
│   │   ├── Chart.yaml
│   │   ├── templates/
│   │   ├── values.yaml                 # Default values
│   │   ├── values-dev.yaml             # DEV overrides
│   │   ├── values-uat.yaml             # UAT overrides
│   │   └── values-prod.yaml            # PROD overrides
│   ├── karpenter-node/                 # NodePool & EC2NodeClass definitions
│   ├── keda/                           # KEDA event-driven autoscaler
│   ├── kube-prometheus-stack/          # Prometheus + Grafana + Alertmanager
│   ├── redis/                          # Redis (Bitnami chart)
│   ├── storage/                        # StorageClass definitions
│   └── traefik/                        # Traefik ingress controller (WIP)
│
├── appsets/                            # ArgoCD ApplicationSet cho từng môi trường
│   ├── dev/appset.yaml
│   ├── uat/appset.yaml
│   └── prod/appset.yaml
│
├── bootstrap/                          # Bootstrap Application (apply thủ công một lần)
│   ├── dev/application.yaml
│   ├── uat/application.yaml
│   └── prod/application.yaml
│
└── projects/                           # ArgoCD AppProject definitions
    ├── dev.yaml
    ├── uat.yaml
    └── prod.yaml
```

---

## Platform Components

| Platform | Mô tả | Namespace |
|----------|-------|-----------|
| `storage` | StorageClass configuration | `kube-system` |
| `karpenter` | Node autoscaling controller | `karpenter` |
| `karpenter-node` | NodePool & EC2NodeClass | `karpenter` |
| `aws-loadbalancer-controller` | AWS ALB/NLB Ingress Controller | `kube-system` |
| `external-secrets` | External Secrets Operator | `external-secrets` |
| `keda` | Event-driven autoscaling | `keda` |
| `kube-prometheus-stack` | Monitoring stack (Prometheus, Grafana, Alertmanager) | `monitoring` |
| `redis` | Redis cache | `apps` (UAT), tuỳ env |
| `traefik` | Traefik ingress controller *(chưa active trong appset)* | `traefik` |

> Mỗi env bật/tắt platform độc lập bằng cách thêm hoặc comment-out entry trong `appsets/{env}/appset.yaml`.

---

## Cơ chế hoạt động

### 1. Bootstrap (một lần duy nhất)

Apply thủ công bootstrap `Application` tương ứng với môi trường. Bootstrap app sẽ đồng bộ 2 resources:

- `projects/{env}.yaml` → **ArgoCD AppProject**
- `appsets/{env}/appset.yaml` → **ApplicationSet**

```
bootstrap/{env}/application.yaml
  └── syncs ──► projects/{env}.yaml        (AppProject)
            └── appsets/{env}/appset.yaml  (ApplicationSet)
                  └── generates ──► Application per platform
```

### 2. ApplicationSet + RollingSync

ApplicationSet dùng **RollingSync strategy** để đảm bảo thứ tự deploy theo `syncWave`. Wave sau chỉ chạy khi tất cả platforms của wave trước đã ở trạng thái `Healthy`.

**DEV:**

| Wave | Platforms |
|------|-----------|
| 1 | `storage` |
| 2 | `aws-loadbalancer-controller` |
| 3 | `external-secrets`, `kube-prometheus-stack`, `keda` |

**UAT:**

| Wave | Platforms |
|------|-----------|
| 1 | `storage`, `karpenter` |
| 2 | `karpenter-node`, `aws-loadbalancer-controller` |
| 3 | `keda`, `redis` |

**PROD:**

| Wave | Platforms |
|------|-----------|
| 1 | `storage` |
| 2 | `aws-loadbalancer-controller` |
| 3 | `external-secrets` |

### 3. Helm values theo môi trường

Mỗi platform là một Helm chart với values files tách biệt:

- `values.yaml` — default values (dùng cho tất cả env nếu không có override)
- `values-{env}.yaml` — override riêng cho từng env

ApplicationSet tự động chọn đúng values file thông qua field `valueFile` trong generator list.

### 4. Sync Policy

Tất cả platforms được cấu hình:

- **Auto-sync** + **self-heal**: ArgoCD tự động sync khi có thay đổi trên `main`
- **Prune**: Tự động xóa resources không còn trong Git
- **ServerSideApply**: Dùng server-side apply để tránh conflict
- **Retry**: Tối đa 3 lần, backoff 30s → 3m

---

## Quick Start

### Yêu cầu

- EKS cluster đang chạy
- ArgoCD đã cài trong cluster (namespace `argocd`)
- `kubectl` đã cấu hình kết nối tới cluster
- Quyền truy cập Git repo

### Deploy bootstrap

Apply một lần duy nhất cho môi trường tương ứng:

```bash
# DEV
kubectl apply -f bootstrap/dev/application.yaml -n argocd

# UAT
kubectl apply -f bootstrap/uat/application.yaml -n argocd

# PROD
kubectl apply -f bootstrap/prod/application.yaml -n argocd
```

Sau khi apply, ArgoCD sẽ tự động:
1. Tạo `AppProject` và `ApplicationSet`
2. Generate `Application` cho từng platform được khai báo trong appset
3. Sync các platforms theo thứ tự wave

### Kiểm tra sau deploy

```bash
# Xem tất cả platform applications
kubectl get applications -n argocd -l type=charts-local

# Xem ApplicationSet status
kubectl get applicationsets -n argocd
```

---

## Cấu hình theo môi trường

| Env  | AppProject | ApplicationSet | Values file |
|------|------------|----------------|-------------|
| dev  | `dev-platforms` | `appsets/dev/appset.yaml` | `values-dev.yaml` |
| uat  | `uat-platforms` | `appsets/uat/appset.yaml` | `values-uat.yaml` |
| prod | `prod-platforms` | `appsets/prod/appset.yaml` | `values-prod.yaml` |

---

## Thêm một platform mới

1. **Tạo Helm chart:**

   ```bash
   mkdir -p platforms/my-platform/templates
   ```

2. **Tạo `Chart.yaml`:**

   ```yaml
   apiVersion: v2
   name: my-platform
   version: 1.0.0
   description: My platform component
   ```

3. **Tạo values files:**

   ```bash
   touch platforms/my-platform/values.yaml
   touch platforms/my-platform/values-dev.yaml
   touch platforms/my-platform/values-uat.yaml
   touch platforms/my-platform/values-prod.yaml
   ```

4. **Thêm Kubernetes templates** vào `platforms/my-platform/templates/`.

5. **Đăng ký trong ApplicationSet** của các env cần deploy:

   ```yaml
   # appsets/{env}/appset.yaml — thêm vào generators.list.elements
   - name: my-platform
     namespace: my-namespace
     syncWave: "3"
     valueFile: values-dev.yaml
   ```

6. **Commit & push** → ArgoCD tự sync.

---

## Workflow thay đổi cấu hình

```bash
# 1. Tạo branch từ main
git checkout -b feat/update-keda

# 2. Chỉnh sửa values hoặc templates
# ...

# 3. Commit & push
git add .
git commit -m "feat(keda): bump replicas for uat"
git push origin feat/update-keda

# 4. Mở Merge Request → review → merge vào main
# 5. ArgoCD tự động detect thay đổi và sync
```

> **Lưu ý**: Chỉ merge vào `main` sau khi đã test trên DEV.

---

## Troubleshooting

### Kiểm tra trạng thái

```bash
# Liệt kê tất cả platform applications
kubectl get applications -n argocd -l type=charts-local

# Chi tiết một application
kubectl describe application karpenter-uat -n argocd

# Xem events & logs pod trong namespace của platform
kubectl get pods -n karpenter
kubectl get pods -n monitoring
```

### Manual sync

```bash
# Dùng ArgoCD CLI
argocd app sync karpenter-uat

# Hoặc kubectl patch
kubectl patch application karpenter-uat -n argocd \
  -p '{"operation":{"initiatedBy":{"username":"manual"},"sync":{"revision":"HEAD"}}}' \
  --type merge
```

### Lỗi thường gặp

| Triệu chứng | Nguyên nhân | Hướng giải quyết |
|-------------|-------------|------------------|
| Platform không xuất hiện trong ArgoCD | Chưa được thêm vào `appsets/{env}/appset.yaml` | Thêm entry và push lên `main` |
| Application `Degraded` / sync failed | Helm render lỗi hoặc resource conflict | Xem `kubectl describe application <name>` và logs ArgoCD controller |
| CRD missing | Platform phụ thuộc CRD của wave trước chưa Ready | Kiểm tra thứ tự `syncWave`, đợi wave trước `Healthy` |
| Resource conflict | Trùng tên/namespace với resource đã tồn tại | Kiểm tra `kubectl get <resource> -n <namespace>` |
| Wave bị kẹt | Một platform trong wave chưa `Healthy` | Xác định platform lỗi, fix rồi sync lại thủ công |

---

## Contributing

1. Tạo feature branch từ `main`.
2. Tuân theo pattern hiện tại: Helm chart + values file per env.
3. Test trên **DEV** trước khi mở MR cho UAT/PROD.
4. Mở Merge Request với mô tả rõ ràng (env ảnh hưởng, lý do thay đổi, checklist test).
5. Cần ít nhất **1 reviewer approve** trước khi merge.
6. Không merge trực tiếp vào `main` mà không có MR.
