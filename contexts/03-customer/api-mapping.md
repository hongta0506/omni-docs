# API Mapping — `internal/customer` (Unified Index)

> Tài liệu điểm vào chuẩn cho toàn bộ API mapping của Bounded Context `03-customer` (`omni-core/internal/customer/interfaces/http/`).

## 1. Phân Rã Theo Tài Liệu Chi Tiết

| Nhóm API | File Đặc Tả | Phạm vi |
|---|---|---|
| **Core Contacts, Leads, Appointments, RFM, Scoring** | [`api-mapping-core.md`](./legacy-mapping/api-mapping-core.md) | `/api/v1/contacts*`, `/api/v1/appointments*`, `/api/v1/contacts/by-zalo-uid/*`, `/api/v1/contacts/duplicates*`, RFM & Lead Scoring |
| **B2B Accounts** | [`mapping-accounts.md`](./legacy-mapping/mapping-accounts.md) | `/api/v1/accounts*`, liên kết `contacts` vào tổ chức |
| **Extended CRM (Tags, Notes, Lists, Lead Pool)** | [`mapping-customer-ext.md`](./legacy-mapping/mapping-customer-ext.md) | Notes, Tag taxonomy, Customer lists, Lead pool & Stuck leads |
