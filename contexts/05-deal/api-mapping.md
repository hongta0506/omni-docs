# Deal & E-commerce — API Mapping Chi Tiết (85 Routes)

> Bounded Context: `internal/deal`  
> Phân rã từ backend Fastify (`modules/deals`, `modules/quotes`, `modules/products`, `modules/order-store`, `modules/order-platform`) sang Go Clean Architecture.

---

## 1. Phân Bổ Tầng Giao Thức (Multi-Protocol Delivery)

- **`interfaces/http/` (REST ServeMux Go 1.22+)**: Flat handlers per resource phục vụ Frontend Web/SPA:
  - `deals_handler.go`: CRUD Deals, chuyển stage Kanban, duyệt Won/Lost (`/api/v1/deals/*`).
  - `deal_stages_handler.go`: Cấu hình Pipeline & Stages (`/api/v1/deal-stages/*`).
  - `quotes_handler.go`: Soạn báo giá, versioning, phê duyệt chiết khấu (`/api/v1/quotes/*`).
  - `products_handler.go`: Danh mục sản phẩm, tồn kho (`/api/v1/products/*`).
  - `pricebook_handler.go`: Bảng giá, chính sách giá sàn (`/api/v1/pricebook/*`).
  - `orders_handler.go`: Đơn hàng đa nền tảng Pancake/KiotViet (`/api/v1/order-store/*`, `/api/v1/pancake/*`).
- **`interfaces/grpc/` (Connect-RPC)**: Expose service `DealService` và `OrderService` cho Inter-service RPC và background syncing daemons.

---

## 2. Bảng Đối Chiếu Chi Tiết Từng Endpoint

### 2.1 Deals & Pipelines (30 Routes)

| Phương thức | Fastify Route Cũ | Go HTTP Handler (`interfaces/http/`) | Go Application CQRS | Connect-RPC Service Method |
|---|---|---|---|---|
| `GET` | `/api/v1/deals` | `deals_handler.go:ListDeals` | `queries.ListDeals` | `ListDeals` |
| `POST` | `/api/v1/deals` | `deals_handler.go:CreateDeal` | `commands.CreateDeal` | `CreateDeal` |
| `GET` | `/api/v1/deals/:id` | `deals_handler.go:GetDeal` | `queries.GetDealDetail` | `GetDealDetail` |
| `PATCH` | `/api/v1/deals/:id` | `deals_handler.go:UpdateDeal` | `commands.UpdateDeal` | `UpdateDeal` |
| `DELETE` | `/api/v1/deals/:id` | `deals_handler.go:DeleteDeal` | `commands.DeleteDeal` | `DeleteDeal` |
| `POST` | `/api/v1/deals/:id/stage` | `deals_handler.go:ChangeStage` | `commands.TransitionDealStage` | `TransitionDealStage` |
| `POST` | `/api/v1/deals/:id/win` | `deals_handler.go:MarkWon` | `commands.MarkDealWon` | `MarkDealWon` |
| `POST` | `/api/v1/deals/:id/lost` | `deals_handler.go:MarkLost` | `commands.MarkDealLost` | `MarkDealLost` |
| `GET` | `/api/v1/deal-stages` | `deal_stages_handler.go:ListStages`| `queries.ListPipelineStages` | `ListPipelineStages` |
| `POST` | `/api/v1/deal-stages` | `deal_stages_handler.go:CreateStage`| `commands.CreatePipelineStage`| `CreatePipelineStage` |
| `PUT` | `/api/v1/deal-stages/reorder`| `deal_stages_handler.go:Reorder` | `commands.ReorderStages` | `ReorderStages` |

### 2.2 Quotes & Pricebook (25 Routes)

| Phương thức | Fastify Route Cũ | Go HTTP Handler (`interfaces/http/`) | Go Application CQRS | Connect-RPC Service Method |
|---|---|---|---|---|
| `GET` | `/api/v1/quotes` | `quotes_handler.go:ListQuotes` | `queries.ListQuotes` | `ListQuotes` |
| `POST` | `/api/v1/quotes` | `quotes_handler.go:CreateQuote` | `commands.DraftQuote` | `DraftQuote` |
| `GET` | `/api/v1/quotes/:id` | `quotes_handler.go:GetQuote` | `queries.GetQuoteDetail` | `GetQuoteDetail` |
| `POST` | `/api/v1/quotes/:id/approve` | `quotes_handler.go:ApproveQuote` | `commands.ApproveQuoteDiscount`| `ApproveQuoteDiscount`|
| `POST` | `/api/v1/quotes/:id/send` | `quotes_handler.go:SendQuote` | `commands.SendQuoteToCustomer` | `SendQuoteToCustomer` |
| `GET` | `/api/v1/quotes/:id/pdf` | `quotes_handler.go:ExportPDF` | `queries.GenerateQuotePDF` | `GenerateQuotePDF` |
| `GET` | `/api/v1/pricebook` | `pricebook_handler.go:List` | `queries.ListPricebookEntries`| `ListPricebookEntries`|
| `PUT` | `/api/v1/pricebook/:id` | `pricebook_handler.go:Update` | `commands.UpdatePricebookEntry`| `UpdatePricebookEntry`|

### 2.3 Products & Multi-channel Orders (30 Routes)

| Phương thức | Fastify Route Cũ | Go HTTP Handler (`interfaces/http/`) | Go Application CQRS | Connect-RPC Service Method |
|---|---|---|---|---|
| `GET` | `/api/v1/products` | `products_handler.go:List` | `queries.ListProducts` | `ListProducts` |
| `POST` | `/api/v1/products` | `products_handler.go:Create` | `commands.CreateProduct` | `CreateProduct` |
| `GET` | `/api/v1/products/:id` | `products_handler.go:Get` | `queries.GetProductDetail` | `GetProductDetail` |
| `PATCH` | `/api/v1/products/:id` | `products_handler.go:Update` | `commands.UpdateProduct` | `UpdateProduct` |
| `POST` | `/api/v1/products/sync` | `products_handler.go:SyncKiotViet` | `commands.SyncKiotVietProducts`| `SyncKiotVietProducts`|
| `GET` | `/api/v1/order-store/orders` | `orders_handler.go:ListOrders` | `queries.ListStoreOrders` | `ListStoreOrders` |
| `POST` | `/api/v1/order-store/orders` | `orders_handler.go:CreateOrder`| `commands.CreateStoreOrder` | `CreateStoreOrder` |
| `POST` | `/api/v1/pancake/webhook` | `orders_handler.go:PancakeWebhook`| `commands.ProcessPancakeOrder` | `ProcessPancakeOrder` |

---

## 3. Bổ Sung Đầy Đủ Endpoints Thực Tế (`omni-core/internal/deal/interfaces/http/`, Kiểm Toán 2026-12-06)

> Tổng thực tế trên `staging`: **174 `HandleFunc`** + 4 Connect-RPC files (`CatalogService`, `DealService`, `OrderService`, `StockService`). Ngoài bảng đối chiếu cốt lõi ở §2, bổ sung đầy đủ các nhóm route thực tế sau:

| Nhóm Nghiệp Vụ | Method & Endpoints Thực Tế | Mô Tả |
|---|---|---|
| **Deals Pipeline, Approvals & Activities** | `GET /api/v1/deals/{metrics,pipeline/summary,pipeline-view,views-count,won-loss-reasons,approvals/pending}`, `GET/POST /api/v1/deals/{dealId}/activities`, `POST /api/v1/deals/{id}/{approve,reject,transition,undo}`, `PUT /api/v1/deals/{id}`, `PUT /api/v1/deals/{id}/lines`, `GET/POST/DELETE /api/v1/deal-stages/{id}`, `GET/PUT/DELETE /api/v1/settings/deal-stages/{id}`, `GET/POST /api/v1/settings/won-loss-reasons`, `POST /api/v1/deals/won-loss-reasons` | Phê duyệt deals, dòng sản phẩm trong deal, chuyển stage linh hoạt, thống kê view & lý do thắng/thua (`#1992`) |
| **Quotes, Revisions, Zalo Send & Contracts** | `GET /api/v1/quotes/{approvals/pending,proposals/pending,{id}/items,{id}/revisions}`, `POST /api/v1/quotes/{preview,{id}/accept,{id}/approve,{id}/reject,{id}/clone-revision,{id}/duplicate,{id}/items,{id}/pricebook-lines,{id}/revisions,{id}/revisions/{revId}/restore,{id}/send-zalo,{id}/version}`, `PATCH /api/v1/quotes/{id}/status`, `PUT/DELETE /api/v1/quotes/{id}/items/{itemId}`, `GET/POST/PATCH/DELETE /api/v1/contracts/{id}` | Phiên bản hóa báo giá, phê duyệt giảm giá, gửi báo giá trực tiếp qua Zalo & quản lý hợp đồng |
| **Public & Admin Product Catalog, Stocks & Pricebooks** | `GET /api/v1/catalog`, `GET/POST/PUT /api/v1/catalog/categories/{id}/parent`, `GET /api/v1/catalog/products`, `POST /api/v1/catalog/products/{id}/{publish,unpublish}`, `GET /api/v1/public/catalog/{categories,products,products/{slug},products/{slug}/availability}`, `GET /api/v1/public/{price-book,pricebook}`, `GET /api/v1/products/{categories,{id}/stocks,inventory-check,stocks,sync/settings,sync/status}`, `POST /api/v1/products/{bulk-import,categories,{id}/approve,{id}/ignore,ignore-all,sync/run}`, `PUT /api/v1/products/sync/settings`, `DELETE /api/v1/products/{id}`, `GET /api/v1/bang-gia`, `GET/POST/PUT/DELETE /api/v1/pricebooks*` (`currencies`, `entries`, `entries/bulk`, `set-default`, `rules`) & `/api/v1/pricebook/*` | Catalog Storefront, kiểm tra tồn kho đa kho (`MULTI-ERP-INVENTORY-SYNC-SPEC.md`), đồng bộ & bảng giá nhiều tiền tệ |
| **Order Store, Pancake & Order Platform** | `GET /api/v1/order-platform/{status,products,orders,orders/list,orders/{id}}`, `PUT /api/v1/order-platform/connection`, `POST /api/v1/order-platform/orders`, `GET /api/v1/order-store/{buyers/unlinked,contacts/{id}/purchases,deals/{id}/order,sellers,status,sync,sync/status,totals/segment,webhook}`, `GET /api/v1/orders/{purchase-segments,unlinked-buyers}`, `POST /api/v1/orders/link-buyer-to-contact`, `POST /api/v1/order-store/{buyers/create-contacts,buyers/link,orders/{id}/link,sync/backfill,sync/run,totals/recompute,webhook/disable,webhook/enable}`, `PUT /api/v1/order-store/{sellers,sync}`, `POST /api/v1/retail/order-store/recompute-totals` (`POST /orders/store/recompute-totals`), `GET/POST/PUT/DELETE /api/v1/pancake/*` (`config`, `debt/{contactId}`, `orders`, `orders/{id}/cancel`, `payment`, `products`, `status`, `warehouses`) | Đồng bộ đơn hàng đa kênh, liên kết khách hàng mua lặp lại, tổng doanh thu & Pancake POS/ERP |

- **Tích hợp 12 MCP Tools (`crm_deal_*`):** `crm_deal_list_pipeline`, `crm_deal_get_detail`, `crm_deal_search_products_stock`, `crm_deal_list_quotes`, `crm_deal_list_orders`, `crm_deal_list_pending_approvals`, `crm_deal_create`, `crm_deal_transition_stage`, `crm_deal_propose_quote`, `crm_deal_send_quote`, `crm_deal_create_order`, `crm_deal_approve_or_reject` — xem [`../07-aiagent/specs/UNIFIED-CRM-MCP-FULL-SYSTEM-SPEC.md`](../07-aiagent/specs/UNIFIED-CRM-MCP-FULL-SYSTEM-SPEC.md) (§5.5).
