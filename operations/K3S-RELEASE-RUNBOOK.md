# K3s Release Runbook — `omni-growth`

> **Single Source of Truth (`omni-docs`).** Updated: `2027-01-02`.
> Hướng dẫn release chuẩn K3s cho hệ sinh thái **`omni-growth`** (`api`, `worker`, `web`, `omni-optimizer`, `camoufox-probe`, `searxng`) từ thư mục `omni-growth/deploy/k8s/`.

---

## 1. Thành Phần K8s Manifest (`omni-growth/deploy/k8s/`)

| File | Resource | Mục đích |
|---|---|---|
| `namespace-configmap.yaml` | `Namespace`, `ConfigMap` | Namespace `omni-growth` & cấu hình không nhạy cảm |
| `secret.example.yaml` | `Secret` *(template)* | Danh sách key bắt buộc (tuyệt đối không commit giá trị thật) |
| `migrate-job.yaml` | `Job` | Chạy `omni-growth-migrate up` trước khi rollout app (`AUTO_MIGRATE=false`) |
| `api-deployment.yaml` | `Deployment`, `Service`, `HPA` | `omni-growth-api` (`:8080`, `/healthz`, `/readyz`, `/metrics`, HPA 2–6) |
| `worker-deployment.yaml` | `Deployment`, `HPA` | `omni-growth-worker` (`:8081`, `/healthz`, `/readyz`, `/metrics`, HPA 2–10) |
| `web-deployment.yaml` | `Deployment`, `Service`, `HPA` | `omni-growth-web` (`:3000`, HPA 2–4) |
| `omni-optimizer.yaml` | `Deployment`, `Service` | OR-Tools optimizer (`:8097`) |
| `camoufox-probe-deployment.yaml` | `Deployment`, `Service` | Live SERP/AI probe (`:8935`, `/dev/shm` `512Mi`) |
| `searxng-deployment.yaml` | `ConfigMap`, `Deployment`, `Service` | Self-hosted metasearch fallback (`:8080`) |
| `ingress.yaml` | `Ingress` (Traefik) | Route `geolytis.com` / `growth.stonekitlabs.com` & `growth-api.stonekitlabs.com` |
| `release.sh` | Script Bash | Quy trình release tự động: preflight → migrate → rollout → verify |

---

## 2. Chuẩn Bị Một Lần (Bootstrap Cluster)

1. **Label node K3s** (khớp `nodeSelector` trong manifest):
   ```bash
   kubectl label nodes <node-name> role=data-ai --overwrite
   ```
2. **Tạo Secret thật** từ template (KHÔNG commit file secret thật vào git):
   ```bash
   cp omni-growth/deploy/k8s/secret.example.yaml /tmp/omni-growth-secrets.yaml
   # Điền giá trị thật cho DATABASE_URL, OMNI_CORE_SERVICE_TOKEN, GROWTH_ADMIN_TOKEN, ...
   kubectl apply -f omni-growth/deploy/k8s/namespace-configmap.yaml
   kubectl apply -f /tmp/omni-growth-secrets.yaml
   rm -f /tmp/omni-growth-secrets.yaml
   ```
3. **Registry pull secret** (nếu GitLab Container Registry private):
   ```bash
   kubectl -n omni-growth create secret docker-registry gitlab-regcred \
     --docker-server=registry.gitlab.com \
     --docker-username=<gitlab-user> \
     --docker-password=<deploy-token>
   ```

---

## 3. Quy Trình Release Chuẩn

```bash
cd /mnt/data/Company/Admatrix/omni-growth
./deploy/k8s/release.sh <image-tag>
```

Các bước script thực hiện:
1. Preflight check (`kubectl` kết nối được cluster, namespace & `omni-growth-secrets` tồn tại).
2. Apply `namespace-configmap.yaml`, `searxng-deployment.yaml`, `camoufox-probe-deployment.yaml`, `omni-optimizer.yaml`.
3. Xóa `Job/omni-growth-migrate` cũ (nếu còn), apply `migrate-job.yaml` và **`kubectl wait --for=condition=complete`** (timeout `180s`). Nếu migration lỗi → dừng ngay, không rollout app.
4. Apply `api-deployment.yaml`, `worker-deployment.yaml`, `web-deployment.yaml`, `ingress.yaml`.
5. Nếu truyền `<image-tag>` (khác `latest`), cập nhật image cho `api`/`worker`/`web` và đợi `kubectl rollout status` từng deployment.

---

## 4. Kiểm Tra Sau Release & Rollback

### Verify
```bash
kubectl -n omni-growth get pods,svc,ingress,hpa
kubectl -n omni-growth logs job/omni-growth-migrate --tail=30
```
Kiểm tra readiness nội bộ:
- `GET http://omni-growth-api/healthz` → `200`
- `GET http://omni-growth-api/readyz` → `200`
- `GET http://camoufox-probe:8935/healthz` → `200`
- `GET http://searxng:8080/healthz` → `200`

### Rollback nhanh
```bash
kubectl -n omni-growth rollout undo deployment/omni-growth-api
kubectl -n omni-growth rollout undo deployment/omni-growth-worker
kubectl -n omni-growth rollout undo deployment/omni-growth-web
```
*(Nếu cần rollback schema DB: chạy `omni-growth-migrate down` có kiểm soát `CONFIRM_DOWN=yes`.)*

---

## 5. Ghi Chú `omni-core`
- `omni-core` hiện vẫn deploy qua Docker Compose + `deploy/deploy-staging.sh` trên `.251` để giữ kết nối Zalo/WS ổn định.
- Khi cần đồng bộ `GET /api/v1/growth/readiness` giữa `.251` và K3s: đảm bảo `OMNI_CORE_SERVICE_TOKEN` trong `omni-growth-secrets` khớp chính xác với biến cùng tên trên `omni-core-staging`.
