# JWT, Entitlement & Service-to-Service Auth Spec

> **Single Source of Truth (`omni-docs`).** Updated: `2027-01-02`.
> Quy định xác thực, phân quyền tenant/project và đóng gói SKU/Entitlement cho mô hình **GitLab Polyrepo Federated Microservices** ([`ADR-004`](./adr/ADR-004-gitlab-polyrepo-federated-microservices.md)).

---

## 1. Nguyên Tắc Chung
1. **Identity Provider (IdP) duy nhất:** `omni-core` (`internal/identity`) là nơi phát hành JWT user & quản lý `tenant_id`, `project_id`, `roles`, và `entitlements` (gói dịch vụ khách mua).
2. **Fail-Closed mặc định:** mọi endpoint nội bộ hoặc cross-service thiếu/sai token hoặc thiếu `X-Tenant-ID` phải trả **`401` / `403` / `503`** (nếu server chưa cấu hình secret), tuyệt đối không fallback sang tenant mặc định.
3. **Cách ly đa tầng:** mọi truy vấn DB ở mọi microservice bắt buộc lọc theo `tenant_id` (và `project_id` đối với dữ liệu cấp project).
4. **Không chia sẻ secret qua Git/docs:** toàn bộ secret nạp từ K3s `Secret` / `.env` server.

---

## 2. Cấu Trúc User JWT Claims (Chuẩn Đích Cho Toàn Hệ Sinh Thái)

```json
{
  "sub": "user-uuid",
  "iss": "omni-identity",
  "aud": ["omni-core", "omni-growth", "omni-gateway"],
  "tenant_id": "tenant-uuid",
  "project_ids": ["project-uuid-1", "project-uuid-2"],
  "roles": ["owner"],
  "plan": "full_suite",
  "features": [
    "growth.audit",
    "growth.spy",
    "growth.plan",
    "growth.seeding_plan",
    "gateway.seeding_exec",
    "crm.chat",
    "crm.deals",
    "crm.storefront",
    "crm.kpi_pnl"
  ],
  "quotas": {
    "max_projects": 5,
    "max_audits_per_month": 50,
    "max_seeding_accounts": 20,
    "max_ai_turns_per_month": 10000
  },
  "iat": 1798850000,
  "exp": 1798853600
}
```

### Quy tắc xác thực cho mọi microservice (kể cả service do team ngoài viết)
- Verify chữ ký JWT bằng public key (JWKS từ Identity) → team ngoài không cần giữ private key.
- Kiểm tra `exp`, `iss`, `aud` chứa tên service của mình.
- Kiểm tra feature flag theo bảng SKU bên dưới trước khi thực thi action tính phí.

---

## 3. Ma Trận Feature Flag Theo Gói Bán (SKU / Bundle)

| Gói bán (SKU) | `features[]` bắt buộc | UI / Service mở khóa |
|---|---|---|
| **1. GEO Phân Tích** (`geo_starter` / `geo_pro`) | `growth.audit`, `growth.spy`, `growth.plan` | `omni-growth` (`geolytis.com`) — không yêu cầu CRM |
| **2. CRM Core** (`crm_core`) | `crm.chat`, `crm.deals`, `crm.storefront`, `crm.kpi_pnl` | `omni-core` + `omni-web-next` + `omni-gateway` |
| **3. Seeding Tổng Thể** (`seeding_bundle`) | `growth.seeding_plan`, `gateway.seeding_exec` | `omni-growth` *(Plan + Laya)* → `omni-gateway` *(Thực thi + Proxy)*; ẩn Deal/Orders/POS |
| **4. Full Suite** (`full_suite`) | Tất cả flags trên | Toàn hệ sinh thái khép kín |

---

## 4. Service-to-Service Auth (Nội Bộ)

| Caller → Callee | Cơ chế Auth hiện tại | Chuẩn hóa tương lai |
|---|---|---|
| `omni-growth` → `omni-core` (`/api/v1/growth/readiness`, `/api/v1/service/...`) | `Authorization: Bearer <OMNI_CORE_SERVICE_TOKEN>` + `X-Tenant-ID` (constant-time compare, fail-closed) | Token riêng theo service + rotation định kỳ 90 ngày |
| `omni-growth` → `camoufox-probe` | `Authorization: Bearer <CAMOUFOX_API_KEY>` | K3s Secret + NetworkPolicy nội bộ |
| `omni-growth` → `system-one-laya` | `SYSTEM_ONE_SECRET` | K3s Secret + VLAN `10.40.96.x` / NetworkPolicy |
| `omni-growth` → `omni-optimizer` | `OPTIMIZER_SECRET` | K3s Secret + NetworkPolicy |
| Async NSQ | Private network / VLAN nội bộ (không expose public internet) | ACL / TLS khi mở rộng multi-region |

### Quy tắc rotation & bảo mật
- So sánh token bằng `crypto/subtle.ConstantTimeCompare`.
- Khi thiếu env secret trên server (`expected == ""`), endpoint trả `503` (fail-closed) thay vì mở cửa.
- Không log giá trị header `Authorization` hoặc token vào Loki/stdout.
- Ghi audit log với `tenant_id`, `service`, `action`, `correlation_id` cho mọi lệnh cross-service làm thay đổi dữ liệu.
