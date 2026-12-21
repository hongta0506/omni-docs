# Toàn Bộ MCP Servers & 112 Tools — Ready-to-Import cho Claude / External Agents

> Cập nhật: `2026-12-21` — **Không chứa token/secret.** Gửi file này trực tiếp cho Claude trên máy khác để hiểu và kết nối đúng vào production `.251`.

---

## 1. Production Remote MCP (`omni-crm-prod` — Dùng từ MỌI máy)

Production `.251` đã mở sẵn Nginx reverse proxy `/mcp/` → `omni-core-staging` (`127.0.0.1:18080`, đang trả `401` khi chưa kèm token).

### 1.1. JSON Import cho Claude Desktop / Claude Code / Cursor
```json
{
  "mcpServers": {
    "omni-crm-prod": {
      "url": "https://workplace.stonekitlabs.com/mcp/v1",
      "headers": {
        "Authorization": "Bearer <MCP_TOKEN>"
      }
    }
  }
}
```

### 1.2. Cách lấy `<MCP_TOKEN>`
1. Đăng nhập CRM production: `https://workplace.stonekitlabs.com`
2. Tạo MCP credential cá nhân qua UI **Cài đặt → Developer / MCP** hoặc gọi:
   - `POST https://workplace.stonekitlabs.com/api/v1/me/mcp-credentials`
   - Revoke / Rotate: `POST /api/v1/me/mcp-credentials/{id}/revoke` | `/rotate`
   - Admin quản lý toàn org: `GET /api/v1/org/user-mcp-credentials`
3. Thay `<MCP_TOKEN>` bằng token vừa tạo **(chỉ lưu cục bộ trên máy dùng Claude, không commit vào git)**.

### 1.3. Endpoints MCP của `omni-core`
| Method | URL | Chức năng |
|---|---|---|
| `POST` | `https://workplace.stonekitlabs.com/mcp/v1` | JSON-RPC Streamable HTTP (`initialize`, `tools/list`, `tools/call`, `resources/*`, `prompts/*`) |
| `GET` | `https://workplace.stonekitlabs.com/mcp/v1` | SSE stream |
| `DELETE` | `https://workplace.stonekitlabs.com/mcp/v1` | Đóng session MCP |
| `GET` | `https://workplace.stonekitlabs.com/mcp/v1/tools` | Liệt kê tools dạng REST |

- **Local dev base URL:** `http://127.0.0.1:8080/mcp/v1`
- **Production internal (`.251`):** `http://127.0.0.1:18080/mcp/v1`

---

## 2. Toàn bộ 112 MCP Tools thực tế trên `omni-core` (10 Bounded Contexts)

> Đã trích xuất trực tiếp từ `omni-core-clean/internal/*/interfaces/mcp/provider.go`.

### 2.1. `deal` — Sản phẩm, Danh mục, Kho, Bảng giá, Deal, Báo giá & Đơn hàng (20 tools)
> **Dùng để thêm / sửa / publish sản phẩm lên Storefront & CRM:**
- `crm_deal_search_products_stock`
- `crm_deal_get_product_detail`
- **`crm_deal_create_product`**
- **`crm_deal_update_product`**
- **`crm_deal_publish_product`**
- **`crm_deal_list_categories`**
- **`crm_deal_manage_category`**
- **`crm_deal_adjust_stock_or_pricebook`**
- **`crm_deal_sync_or_import_products`**
- `crm_deal_list_pipeline`
- `crm_deal_get_detail`
- `crm_deal_list_quotes`
- `crm_deal_list_orders`
- `crm_deal_list_pending_approvals`
- `crm_deal_create`
- `crm_deal_transition_stage`
- `crm_deal_propose_quote`
- `crm_deal_send_quote`
- `crm_deal_create_order`
- `crm_deal_approve_or_reject`

### 2.2. `storefront` — Đơn Storefront, Khuyến mãi, COD, Đối soát ngân hàng (13 tools)
- `crm_storefront_list_orders`
- `crm_storefront_confirm_order`
- `crm_storefront_list_coupons_promotions`
- `crm_storefront_create_or_issue_coupon`
- `crm_storefront_list_reconciliation_queue`
- `crm_storefront_match_bank_reconciliation`
- `crm_storefront_get_payment_vat_config`
- `crm_storefront_list_content_blocks`
- `crm_storefront_create_order_from_chat`
- `crm_storefront_send_payment_qr`
- `crm_storefront_manage_shipping`
- `crm_storefront_manage_admin_page`
- `crm_storefront_update_order_payment_sources`

### 2.3. `customer` — Lead, Contact, B2B Account, Lịch hẹn, Trùng lặp (13 tools)
- `crm_customer_lookup_lead`
- `crm_customer_search_contacts`
- `crm_customer_get_360`
- `crm_customer_get_score_rfm`
- `crm_customer_list_accounts_b2b`
- `crm_customer_list_appointments`
- `crm_customer_check_duplicates`
- `crm_customer_add_note`
- `crm_customer_create_contact`
- `crm_customer_update_contact`
- `crm_customer_create_appointment`
- `crm_customer_assign_staff`
- `crm_customer_manage_lists`

### 2.4. `marketing` — Tag, Broadcast, Sequence, Spy Crawler, Social Posts (13 tools)
- `crm_marketing_list_tags`
- `crm_marketing_assign_contact_tags`
- `crm_marketing_list_broadcasts_sequences`
- `crm_marketing_preview_audience_count`
- `crm_marketing_create_automation_flow`
- `crm_marketing_enroll_contact_flow`
- `crm_marketing_create_broadcast_draft`
- `crm_marketing_activate_broadcast`
- `crm_marketing_list_competitor_watchlist`
- `crm_marketing_list_viral_feed`
- `crm_marketing_trigger_spy_crawl`
- `crm_marketing_list_social_posts`
- `crm_marketing_draft_or_schedule_post`

### 2.5. `channel` — Đa kênh (Zalo, TG, WA, FB, LINE), Proxy, DLQ, Browser Worker (12 tools)
- `crm_channel_list_accounts`
- `crm_channel_get_account_health`
- `crm_channel_list_zalo_groups`
- `crm_channel_list_zalo_friends`
- `crm_channel_list_dlq_messages`
- `crm_channel_list_egress_proxies`
- `crm_channel_reconnect_account`
- `crm_channel_toggle_auto_reply`
- `crm_channel_trigger_group_scan`
- `crm_channel_redrive_dlq`
- `crm_channel_list_browser_workers`
- `crm_channel_manage_browser_target`

### 2.6. `conversation` — Inbox, Tin nhắn, Takeover, Media, Forward (12 tools)
- `crm_conversation_list_inbox`
- `crm_conversation_get_messages`
- `crm_conversation_list_shared_assets`
- `crm_conversation_list_presets`
- `crm_conversation_search_media`
- `crm_conversation_manage_folders`
- `crm_conversation_toggle_takeover`
- `crm_conversation_mark_read`
- `crm_conversation_send_message`
- `crm_conversation_forward_message`
- `crm_conversation_sync_history`
- `crm_conversation_upload_media`

### 2.7. `aiagent` — Knowledge Base, Agents, Radar, Work Items (9 tools)
- `crm_aiagent_search_guide`
- `crm_aiagent_search_knowledge_base`
- `crm_aiagent_list_agents_providers`
- `crm_aiagent_get_company_profile`
- `crm_aiagent_list_radar_signals`
- `crm_aiagent_list_metric_advice`
- `crm_aiagent_list_work_items`
- `crm_aiagent_resolve_radar_signal`
- `crm_aiagent_ingest_knowledge_doc`

### 2.8. `identity` — Context, Quota, Users, Teams, Roles, Audit Logs (8 tools)
- `crm_identity_get_current_context`
- `crm_identity_get_quota_status`
- `crm_identity_list_users`
- `crm_identity_list_departments_teams`
- `crm_identity_list_roles_permissions`
- `crm_identity_list_crm_statuses`
- `crm_identity_list_audit_logs`
- `crm_identity_update_user_preferences`

### 2.9. `serviceapi` — Analytics & Báo cáo (7 tools)
- `crm_analytics_get_overview`
- `crm_analytics_get_sla_response_time`
- `crm_analytics_get_sales_funnel`
- `crm_analytics_get_team_scorecard`
- `crm_analytics_get_nick_fleet_report`
- `crm_analytics_get_engagement_crm_usage`
- `crm_analytics_run_saved_report`

### 2.10. `content` — Bài viết, Trang nội dung & Content Block Storefront (5 tools)
- `crm_content_list_posts_pages`
- `crm_content_get_by_slug`
- `crm_content_upsert_post_draft`
- `crm_content_publish_item`
- `crm_content_manage_storefront_block`

---

## 3. MCP Local cho Coding Agents (`rem-graph` — CHỈ dùng trên máy Linux này)

Không truy cập được từ máy khác / không chạm DB production.

```json
{
  "mcpServers": {
    "rem-graph": {
      "url": "http://127.0.0.1:8111/mcp"
    }
  }
}
```
- **Systemd service:** `rem-graph-mcp.service` (`active`)
- **Tools (5):** `rem_graph_search`, `rem_graph_node`, `rem_graph_callers`, `rem_graph_explore`, `rem_graph_semantic`
- **12 repo đã index:**
  - Admatrix: `omni-core-clean`, `omni-web-next`, `omni-storefront`, `omni-docs`
  - Bipage: `lottery`, `lottery-crawler`, `xskt24h-docs`, `xskt24h-nakama-runtime`
  - Football: `football-intelligence-platform`, `football-intelligence-frontend`, `football-intelligence-crawler`, `football-intelligence-docs`

---

## 4. Worker MCP nội bộ khác
- **Camoufox Worker MCP:** `omni-core-clean/services/camoufox-worker/mcp_server.py` (chạy nội bộ cùng browser worker).

---

## 5. Ghi chú kiểm tra nhanh cho Claude trên máy khác
1. Gọi `tools/list` qua `https://workplace.stonekitlabs.com/mcp/v1` với header `Authorization: Bearer <MCP_TOKEN>`.
2. Để thêm sản phẩm: gọi `crm_deal_list_categories` lấy `categoryId` → gọi `crm_deal_create_product` → (tuỳ chọn) upload ảnh qua `crm_conversation_upload_media` hoặc `POST /api/v1/media/upload` → gọi `crm_deal_publish_product`.
3. Lưu ý `nginx` trên `.251` hiện proxy `/mcp/` (có dấu `/` cuối) — luôn dùng `/mcp/v1` thay vì `/mcp`.
