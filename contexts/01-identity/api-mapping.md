# Identity & Settings — Ánh Xạ Endpoint Chi Tiết (72 Routes)

> Tài liệu đối chiếu chi tiết 72 API routes từ module `auth`, `rbac`, `privacy`, `users`, `departments`, `settings` sang **Go Clean CQRS Handlers** và **Connect-RPC Services**.

---

## 0. Phân Bổ Tầng Giao Thức (Multi-Protocol Delivery)

- **`interfaces/http/` (REST ServeMux Go 1.22+)**: Flat HTTP Handlers per resource (`/api/v1/auth/*`, `/api/v1/users/*`, `/api/v1/departments/*`, `/api/v1/rbac/*`, `/api/v1/settings/*`):
  - `auth_handler.go`: Đăng nhập, đăng ký, refresh token, thu hồi phiên làm việc, MFA.
  - `users_handler.go`: CRUD người dùng, phân bổ phòng ban, reset mật khẩu nhân viên.
  - `departments_handler.go`: Cây cơ cấu tổ chức và phòng ban.
  - `rbac_handler.go`: Vai trò (roles), nhóm quyền hạn (permission groups), ma trận quyền.
  - `privacy_handler.go`: Mặt nạ dữ liệu khách hàng (data masking rules).
  - `settings_handler.go`: Cấu hình hệ thống Tenant.
- **`interfaces/grpc/` (Connect-RPC)**: Expose service `IdentityService` cho Inter-service token verification và RPC callers.

---

## 1. Module Auth & Phiên Đăng Nhập (35 Endpoints)

| HTTP Method | Route Cũ (Fastify) | Go Handler (CQRS) | Connect-RPC Service & Method | Mô Tả Nghiệp Vụ |
|---|---|---|---|---|
| `POST` | `/api/v1/auth/login` | `commands.LoginHandler` | `IdentityService.Login` | Đăng nhập bằng Email/Password, cấp JWT Access + Refresh token |
| `POST` | `/api/v1/auth/register` | `commands.RegisterHandler` | `IdentityService.Register` | Đăng ký tài khoản và khởi tạo Tenant mới |
| `POST` | `/api/v1/auth/refresh-token` | `commands.RefreshTokenHandler` | `IdentityService.RefreshToken` | Cấp mới access token bằng refresh token (xoay vòng token) |
| `POST` | `/api/v1/auth/logout` | `commands.LogoutHandler` | `IdentityService.Logout` | Hủy session, đưa JWT JTI vào Redis blacklist |
| `POST` | `/api/v1/auth/forgot-password` | `commands.ForgotPasswordHandler` | `IdentityService.ForgotPassword` | Tạo reset token và gửi email khôi phục mật khẩu |
| `POST` | `/api/v1/auth/reset-password` | `commands.ResetPasswordHandler` | `IdentityService.ResetPassword` | Đặt lại mật khẩu mới với reset token |
| `POST` | `/api/v1/auth/change-password` | `commands.ChangePasswordHandler` | `IdentityService.ChangePassword` | Đổi mật khẩu cho user đang đăng nhập |
| `GET` | `/api/v1/auth/me` | `queries.GetCurrentUserHandler` | `IdentityService.GetCurrentUser` | Lấy profile và danh sách quyền của user hiện tại |
| `PUT` | `/api/v1/auth/me` | `commands.UpdateProfileHandler` | `IdentityService.UpdateProfile` | Cập nhật thông tin cá nhân (tên, avatar, điện thoại) |
| `POST` | `/api/v1/auth/mfa/enable` | `commands.EnableMFAHandler` | `IdentityService.EnableMFA` | Khởi tạo xác thực 2 yếu tố TOTP (QR code) |
| `POST` | `/api/v1/auth/mfa/verify` | `commands.VerifyMFAHandler` | `IdentityService.VerifyMFA` | Xác thực OTP TOTP để kích hoạt MFA |
| `POST` | `/api/v1/auth/mfa/disable` | `commands.DisableMFAHandler` | `IdentityService.DisableMFA` | Hủy xác thực 2 yếu tố (cần mật khẩu xác nhận) |
| `GET` | `/api/v1/auth/sessions` | `queries.ListSessionsHandler` | `IdentityService.ListSessions` | Danh sách các thiết bị đang đăng nhập |
| `DELETE` | `/api/v1/auth/sessions/:id` | `commands.RevokeSessionHandler` | `IdentityService.RevokeSession` | Đăng xuất thiết bị từ xa |
| `DELETE` | `/api/v1/auth/sessions/other` | `commands.RevokeOtherSessionsHandler` | `IdentityService.RevokeOtherSessions` | Đăng xuất khỏi tất cả các thiết bị khác |
| `GET` | `/api/v1/auth/api-keys` | `queries.ListApiKeysHandler` | `IdentityService.ListApiKeys` | Danh sách API Key của user/tenant |
| `POST` | `/api/v1/auth/api-keys` | `commands.CreateApiKeyHandler` | `IdentityService.CreateApiKey` | Tạo mới API Key có giới hạn quyền |
| `DELETE` | `/api/v1/auth/api-keys/:id` | `commands.RevokeApiKeyHandler` | `IdentityService.RevokeApiKey` | Thu hồi API Key |
| `POST` | `/api/v1/auth/switch-tenant` | `commands.SwitchTenantHandler` | `IdentityService.SwitchTenant` | Chuyển đổi workspace/tenant làm việc |
| `GET` | `/api/v1/auth/tenants` | `queries.ListUserTenantsHandler` | `IdentityService.ListUserTenants` | Danh sách các tenant mà user tham gia |
| `POST` | `/api/v1/auth/verify-email` | `commands.VerifyEmailHandler` | `IdentityService.VerifyEmail` | Xác nhận email tài khoản qua token |
| `POST` | `/api/v1/auth/resend-verification` | `commands.ResendVerificationHandler` | `IdentityService.ResendVerification` | Gửi lại email xác nhận tài khoản |
| `GET` | `/api/v1/auth/audit-logs` | `queries.ListAuthAuditLogsHandler` | `IdentityService.ListAuthAuditLogs` | Lịch sử đăng nhập, đổi mật khẩu, IP truy cập |
| `POST` | `/api/v1/auth/sso/google` | `commands.GoogleLoginHandler` | `IdentityService.SSOGoogle` | Đăng nhập SSO qua Google OAuth 2.0 |
| `POST` | `/api/v1/auth/sso/callback` | `commands.SSOCallbackHandler` | `IdentityService.SSOCallback` | Callback xử lý token SSO |
| `GET` | `/api/v1/auth/invitations/:token` | `queries.GetInvitationHandler` | `IdentityService.GetInvitation` | Kiểm tra tính hợp lệ của lời mời vào tenant |
| `POST` | `/api/v1/auth/invitations/accept` | `commands.AcceptInvitationHandler` | `IdentityService.AcceptInvitation` | Chấp nhận lời mời tham gia workspace |
| `POST` | `/api/v1/auth/invitations/reject` | `commands.RejectInvitationHandler` | `IdentityService.RejectInvitation` | Từ chối lời mời |
| `GET` | `/api/v1/auth/permissions/check` | `queries.CheckPermissionHandler` | `IdentityService.CheckPermission` | Kiểm tra nhanh quyền hạn cho UI feature flag |
| `POST` | `/api/v1/auth/lock-screen` | `commands.LockScreenHandler` | `IdentityService.LockScreen` | Khóa phiên màn hình tạm thời |
| `POST` | `/api/v1/auth/unlock-screen` | `commands.UnlockScreenHandler` | `IdentityService.UnlockScreen` | Mở khóa màn hình bằng mã PIN/mật khẩu |
| `GET` | `/api/v1/auth/security-settings`| `queries.GetSecuritySettingsHandler`| `IdentityService.GetSecuritySettings` | Xem chính sách mật khẩu, thời gian hết hạn session |
| `PUT` | `/api/v1/auth/security-settings`| `commands.UpdateSecuritySettingsHandler`| `IdentityService.UpdateSecuritySettings` | Cập nhật chính sách an toàn thông tin tenant |
| `POST` | `/api/v1/auth/impersonate` | `commands.ImpersonateUserHandler` | `IdentityService.Impersonate` | SuperAdmin đăng nhập giả lập hỗ trợ khách hàng |
| `POST` | `/api/v1/auth/stop-impersonate`| `commands.StopImpersonateHandler` | `IdentityService.StopImpersonate` | Thoát chế độ đăng nhập giả lập |

---

## 2. Module RBAC & Phân Quyền (18 Endpoints)

| HTTP Method | Route Cũ (Fastify) | Go Handler (CQRS) | Connect-RPC Service & Method | Mô Tả Nghiệp Vụ |
|---|---|---|---|---|
| `GET` | `/api/v1/rbac/roles` | `queries.ListRolesHandler` | `RBACService.ListRoles` | Lấy danh sách vai trò trong tenant |
| `POST` | `/api/v1/rbac/roles` | `commands.CreateRoleHandler` | `RBACService.CreateRole` | Tạo mới vai trò tùy chỉnh |
| `GET` | `/api/v1/rbac/roles/:id` | `queries.GetRoleHandler` | `RBACService.GetRole` | Xem chi tiết vai trò và danh mục quyền |
| `PUT` | `/api/v1/rbac/roles/:id` | `commands.UpdateRoleHandler` | `RBACService.UpdateRole` | Sửa tên, mô tả và cấp quyền cho vai trò |
| `DELETE` | `/api/v1/rbac/roles/:id` | `commands.DeleteRoleHandler` | `RBACService.DeleteRole` | Xóa vai trò tùy chỉnh (chặn xóa vai trò hệ thống) |
| `GET` | `/api/v1/rbac/permissions` | `queries.ListPermissionsHandler` | `RBACService.ListPermissions` | Danh mục toàn bộ quyền hệ thống phân theo nhóm |
| `GET` | `/api/v1/rbac/permission-groups` | `queries.ListPermGroupsHandler` | `RBACService.ListPermissionGroups` | Danh sách nhóm quyền nghiệp vụ |
| `POST` | `/api/v1/rbac/roles/:id/permissions` | `commands.AssignRolePermsHandler` | `RBACService.AssignPermissions` | Gán danh sách quyền cho vai trò |
| `DELETE` | `/api/v1/rbac/roles/:id/permissions` | `commands.RemoveRolePermsHandler` | `RBACService.RemovePermissions` | Thu hồi quyền khỏi vai trò |
| `GET` | `/api/v1/rbac/users/:id/roles` | `queries.GetUserRolesHandler` | `RBACService.GetUserRoles` | Lấy các vai trò của 1 nhân viên |
| `POST` | `/api/v1/rbac/users/:id/roles` | `commands.AssignUserRolesHandler` | `RBACService.AssignUserRoles` | Phân vai trò cho nhân viên |
| `DELETE` | `/api/v1/rbac/users/:id/roles/:role_id` | `commands.RemoveUserRoleHandler` | `RBACService.RemoveUserRole` | Xóa vai trò khỏi nhân viên |
| `GET` | `/api/v1/rbac/scopes` | `queries.ListScopesHandler` | `RBACService.ListScopes` | Danh sách phạm vi dữ liệu (Global/Tenant/Dept/Own) |
| `PUT` | `/api/v1/rbac/users/:id/scope` | `commands.UpdateUserScopeHandler` | `RBACService.UpdateUserScope` | Giới hạn phạm vi dữ liệu của nhân viên |
| `POST` | `/api/v1/rbac/roles/clone` | `commands.CloneRoleHandler` | `RBACService.CloneRole` | Sao chép nhanh một vai trò có sẵn |
| `GET` | `/api/v1/rbac/roles/:id/users` | `queries.ListUsersByRoleHandler` | `RBACService.ListUsersByRole` | Danh sách nhân viên đang giữ vai trò |
| `GET` | `/api/v1/rbac/matrix` | `queries.GetPermissionMatrixHandler` | `RBACService.GetMatrix` | Ma trận quyền tổng quan của toàn bộ roles |
| `POST` | `/api/v1/rbac/matrix/batch-update` | `commands.BatchUpdateMatrixHandler` | `RBACService.BatchUpdateMatrix` | Cập nhật ma trận phân quyền hàng loạt |

---

## 3. Module Privacy & Che Dữ Liệu (9 Endpoints)

| HTTP Method | Route Cũ (Fastify) | Go Handler (CQRS) | Connect-RPC Service & Method | Mô Tả Nghiệp Vụ |
|---|---|---|---|---|
| `GET` | `/api/v1/privacy/masking-rules` | `queries.ListMaskingRulesHandler` | `PrivacyService.ListMaskingRules` | Danh sách quy tắc che số điện thoại, CCCD, email |
| `POST` | `/api/v1/privacy/masking-rules` | `commands.CreateMaskingRuleHandler` | `PrivacyService.CreateMaskingRule` | Tạo quy tắc che dữ liệu mới |
| `PUT` | `/api/v1/privacy/masking-rules/:id`| `commands.UpdateMaskingRuleHandler` | `PrivacyService.UpdateMaskingRule` | Cập nhật phạm vi áp dụng quy tắc che |
| `DELETE`| `/api/v1/privacy/masking-rules/:id`| `commands.DeleteMaskingRuleHandler` | `PrivacyService.DeleteMaskingRule` | Xóa quy tắc che dữ liệu |
| `POST` | `/api/v1/privacy/unmask` | `commands.UnmaskDataHandler` | `PrivacyService.UnmaskData` | Giải mã hiển thị SĐT gốc (yêu cầu quyền + ghi audit) |
| `GET` | `/api/v1/privacy/audit-logs` | `queries.ListPrivacyAuditLogsHandler` | `PrivacyService.ListAuditLogs` | Lịch sử nhân viên đã unmask dữ liệu khách hàng |
| `GET` | `/api/v1/privacy/settings` | `queries.GetPrivacySettingsHandler` | `PrivacyService.GetSettings` | Xem cài đặt bảo mật và lưu vết cuộc gọi/chat |
| `PUT` | `/api/v1/privacy/settings` | `commands.UpdatePrivacySettingsHandler` | `PrivacyService.UpdateSettings` | Cấu hình bật/tắt ghi âm, thời gian lưu log |
| `POST` | `/api/v1/privacy/export-audit` | `commands.ExportPrivacyAuditHandler` | `PrivacyService.ExportAudit` | Xuất file báo cáo tuân thủ quyền riêng tư |

---

## 4. Module Users, Departments & Settings (10 Endpoints)

| HTTP Method | Route Cũ (Fastify) | Go Handler (CQRS) | Connect-RPC Service & Method | Mô Tả Nghiệp Vụ |
|---|---|---|---|---|
| `GET` | `/api/v1/users` | `queries.ListUsersHandler` | `IdentityService.ListUsers` | Danh sách nhân viên trong tenant (Query: `common.UserFilter` embed `PaginationParam`; Trả về `PageResult[*domain.User]`) |
| `POST` | `/api/v1/users` | `commands.CreateUserHandler` | `IdentityService.CreateUser` | Thêm mới nhân viên, gửi email kích hoạt |
| `GET` | `/api/v1/users/:id` | `queries.GetUserHandler` | `IdentityService.GetUser` | Chi tiết hồ sơ nhân viên, phòng ban, vai trò |
| `PUT` | `/api/v1/users/:id` | `commands.UpdateUserHandler` | `IdentityService.UpdateUser` | Cập nhật chức danh, phòng ban, trạng thái |
| `DELETE` | `/api/v1/users/:id` | `commands.DeactivateUserHandler` | `IdentityService.DeactivateUser` | Vô hiệu hóa tài khoản nhân viên |
| `GET` | `/api/v1/departments` | `queries.ListDepartmentsHandler` | `OrganizationService.ListDepartments` | Cây sơ đồ phòng ban công ty |
| `POST` | `/api/v1/departments` | `commands.CreateDepartmentHandler` | `OrganizationService.CreateDepartment` | Tạo phòng ban mới |
| `PUT` | `/api/v1/departments/:id` | `commands.UpdateDepartmentHandler` | `OrganizationService.UpdateDepartment` | Sửa tên, đổi trưởng phòng, chuyển nhánh cấp trên |
| `DELETE` | `/api/v1/departments/:id` | `commands.DeleteDepartmentHandler` | `OrganizationService.DeleteDepartment` | Xóa phòng ban (chuyển nhân viên sang phòng khác) |
| `GET` | `/api/v1/settings/organization` | `queries.GetTenantSettingsHandler` | `OrganizationService.GetSettings` | Cấu hình chung của tenant: logo, múi giờ, định dạng tiền |

---

## 5. Bổ Sung Đầy Đủ Endpoints Thực Tế (`omni-core/internal/identity/interfaces/http/`, Kiểm Toán 2026-12-06)

> Tổng thực tế trên `staging`: **151 `HandleFunc` (`146` unique `Method + Path`)** + Connect-RPC `IdentityService`. Ngoài 72 routes chuẩn ở §1–§4, bổ sung đầy đủ các nhóm route thực tế sau:

| Nhóm Nghiệp Vụ | Method & Endpoints Thực Tế | Mô Tả |
|---|---|---|
| **Me, Profile, Preferences & Onboarding** | `GET /api/v1/me`, `GET /api/v1/profile`, `PATCH /api/v1/me/profile`, `POST /api/v1/me/avatar`, `POST /api/v1/me/change-password`, `POST /api/v1/me/setup-password`, `GET/PUT/DELETE /api/v1/me/preferences/{key}`, `GET /api/v1/me/onboarding`, `POST /api/v1/me/onboarding/{dismiss,reopen,skip-step}`, `GET/PATCH/DELETE /api/v1/me/internal-contact` (& `check-handshake`, `confirm`, `resend-*`), `PUT/PATCH /api/v1/users/me` | Quản lý hồ sơ cá nhân, tùy chọn giao diện, onboarding wizard và internal contact |
| **Users, Zalo Provisioning & Teams Tree** | `POST /api/v1/users/{provision,bulk-assign,create-with-zalo,onboard-zalo,check-zalo-by-phone,{id}/handoff}`, `PATCH /api/v1/users/{id}/max-privacy-nicks`, `PUT /api/v1/users/{id}/password`, `GET/POST/PUT/DELETE /api/v1/teams`, `GET/POST/DELETE /api/v1/teams/{id}/members/{userId}`, `GET /api/v1/departments/{id}/members-tree`, `POST/DELETE /api/v1/departments/{id}/members/{userId}`, `PATCH /api/v1/departments/{id}` | Provisioning nhân viên gắn nick Zalo, bàn giao ca (`handoff`), cơ cấu Teams & Tree phòng ban |
| **RBAC Permission Groups & Legacy Migration** | `GET/POST/PUT/DELETE /api/v1/permission-groups/{id}`, `GET /api/v1/permission-groups/meta`, `GET /api/v1/rbac/users`, `PATCH /api/v1/rbac/users/{id}/permission-group`, `POST /api/v1/admin/rbac/{migrate-legacy-users,seed-default-groups}` | Nhóm quyền chuẩn hóa & chuyển đổi phân quyền người dùng |
| **Entitlements, Quotas & Tenants Admin** | `GET/POST /api/v1/admin/tenants`, `PUT/DELETE /api/v1/admin/tenants/{id}`, `POST /api/v1/admin/tenants/{id}/suspend`, `GET /api/v1/admin/entitlements`, `GET/PUT /api/v1/admin/entitlements/{orgId}`, `GET /api/v1/admin/user-quotas`, `PUT /api/v1/admin/user-quotas/{userId}`, `GET /api/v1/my/entitlement`, `POST /api/v1/my/entitlement/nicks`, `GET /api/v1/my/usage-quota`, `POST /api/v1/admin/run-detector` | Phân bổ gói cước, quota AI/Nicks theo vai trò (`SPEC-ARCH-QUOTA-001`) |
| **Migration Vault Sync & E2EE Media** | `GET /api/v1/migration/vault-sync/{status,download,media/manifest,media/{token}}`, `POST /api/v1/migration/vault-sync/{generate,ack}` | Đồng bộ vault tin nhắn & manifest ảnh liên thiết bị |
| **Privacy Lock, OTP & Audit Trails** | `GET /api/v1/privacy/{status,otp/status,audit-logs}`, `POST /api/v1/privacy/{lock,otp/request,otp/verify,unmask}`, `GET /api/v1/audit-logs`, `GET /api/v1/activity-logs`, `GET /api/v1/security/audit-logs` | Khóa bảo mật OTP trước khi unmask PII & tra cứu audit logs |
| **Settings, Webhooks, Retail Channel & Dashboard KPI** | `GET/PUT /api/v1/settings`, `GET /api/v1/settings/{branding,api-key,crm-statuses,retail-channel,retail-channel/sync-progress,webhook}`, `GET /api/v1/branding`, `GET /api/v1/public/org-branding`, `GET/POST /api/v1/setup/status` (`/api/v1/setup`), `POST/PUT/DELETE /api/v1/settings/{crm-statuses,statuses/reorder,statuses/{id},api-key/generate,webhook,webhook/test,retail-channel/kiotviet*}`, `GET/POST/DELETE /api/v1/filter-presets/{id}`, `GET /api/v1/dashboard/{kpi,message-volume,pipeline,sources}` | Cấu hình hệ thống, tích hợp KiotViet, Filter Presets & số liệu KPI tổng quan |
| **Auth Sessions & Misc Operational Routes** | `POST /api/v1/auth/{refresh,setup-password,switch-tenant}`, `POST /api/v1/auth/sessions/{{id}/revoke,revoke-others}`, `POST /api/v1/service-operations/{service}/{operation}`, `POST /api/v1/work-items/{id}/comments`, `GET /api/v1/notifications`, `GET /api/v1/system-notifications/{logs,unread-count}` | Quản lý phiên làm việc, thông báo & tác vụ vận hành |

- **Tích hợp 8 MCP Tools (`crm_identity_*`):** `crm_identity_get_current_context`, `crm_identity_get_quota_status`, `crm_identity_list_users`, `crm_identity_list_departments_teams`, `crm_identity_list_roles_permissions`, `crm_identity_list_crm_statuses`, `crm_identity_list_audit_logs`, `crm_identity_update_user_preferences` — xem [`../07-aiagent/specs/UNIFIED-CRM-MCP-FULL-SYSTEM-SPEC.md`](../07-aiagent/specs/UNIFIED-CRM-MCP-FULL-SYSTEM-SPEC.md) (§5.1).
