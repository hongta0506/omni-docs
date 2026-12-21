# Danh sách MCP Servers (Ready-to-Import)

> Cập nhật: `2026-12-21` — Không chứa token/secret. Dùng file này để agent khác import nhanh cấu hình MCP trên máy hoặc tích hợp với `omni-core`.

---

## 1. Active MCP Server cho Coding Agents (`rem-graph`)

Dùng chung cho cả `agy1` (`/home/hongta/.gemini/config/mcp_config.json`) và `agy-acc2` (`/home/hongta/agy-acc2/.gemini/config/mcp_config.json`).

### 1.1. Config JSON để import
```json
{
  "mcpServers": {
    "rem-graph": {
      "url": "http://127.0.0.1:8111/mcp"
    }
  }
}
```

### 1.2. Runtime / Service
- **Systemd user service:** `rem-graph-mcp.service` (`active`, auto-restart)
- **Unit path:** `/home/hongta/.config/systemd/user/rem-graph-mcp.service`
- **ExecStart:** `/home/hongta/agy-acc2/.local/bin/rem-graph serve --http --http-addr 127.0.0.1:8111`
- **Kiểm tra trạng thái:** `systemctl --user status rem-graph-mcp.service`

### 1.3. Tools được expose (5 tools)
| Tool | Chức năng |
|---|---|
| `rem_graph_search` | Tìm symbol theo tên, `Type::method`, hoặc domain phrase (luôn truyền `projectPath`). |
| `rem_graph_node` | Đọc body chính xác của symbol (`symbols: [...]`) thay vì đọc nguyên file dài. |
| `rem_graph_callers` | Kiểm tra blast radius / mọi caller trước khi sửa hàm/gate/type dùng chung. |
| `rem_graph_explore` | Khám phá cấu trúc repo/module nhanh. |
| `rem_graph_semantic` | Tìm kiếm ngữ nghĩa trên index AST/FTS5/semantic. |

### 1.4. 12 repo đã index sẵn (truyền vào `projectPath`)
**Admatrix (4):**
- `/mnt/data/Company/Admatrix/omni-core-clean`
- `/mnt/data/Company/Admatrix/omni-web-next`
- `/mnt/data/Company/Admatrix/omni-storefront`
- `/mnt/data/Company/Admatrix/omni-docs`

**Bipage / XSKT24h (4):**
- `/mnt/data/Company/Bipage/lottery`
- `/mnt/data/Company/Bipage/lottery-crawler`
- `/mnt/data/Company/Bipage/xskt24h-docs`
- `/mnt/data/Company/Bipage/xskt24h-nakama-runtime`

**Football (4):**
- `/mnt/data/Company/Football/football-intelligence-platform`
- `/mnt/data/Company/Football/football-intelligence-frontend`
- `/mnt/data/Company/Football/football-intelligence-crawler`
- `/mnt/data/Company/Football/football-intelligence-docs`

> **Lưu ý `git worktree`:** Khi tạo worktree mới, chạy `rem-graph init --parent` trong worktree để chia sẻ base SQLite index (~3 MB delta). Không commit `.rem-graph/`.

---

## 2. MCP Endpoints tích hợp sẵn trong `omni-core`

Dành cho AI Agent / external client kết nối trực tiếp vào CRM (yêu cầu MCP credential / Bearer token của tenant):

| Method | Path | Ghi chú |
|---|---|---|
| `POST` | `/mcp` | JSON-RPC endpoint (Streamable HTTP) |
| `GET` | `/mcp` | SSE stream |
| `DELETE` | `/mcp` | Đóng session MCP |
| `POST` | `/mcp/v1` | JSON-RPC endpoint v1 |
| `GET` | `/mcp/v1` | SSE stream v1 |
| `DELETE` | `/mcp/v1` | Đóng session MCP v1 |
| `GET` | `/mcp/v1/tools` | Liệt kê tools qua REST |

- **Base URL local:** `http://127.0.0.1:8080` (hoặc `https://api-crmlocal.stonekitlabs.com`)
- **Base URL prod `.251`:** `http://127.0.0.1:18080` (internal)
- **Quản lý MCP credentials:**
  - `GET/POST /api/v1/me/mcp-credentials`
  - `POST /api/v1/me/mcp-credentials/{id}/revoke`
  - `POST /api/v1/me/mcp-credentials/{id}/rotate`
  - `GET /api/v1/org/user-mcp-credentials`
  - `POST /api/v1/org/user-mcp-credentials/{id}/revoke`
- **Source:** `omni-core-clean/cmd/server/wire_mcp.go`, `internal/aiagent/interfaces/http/mcp_unified_handler.go`, `internal/identity/interfaces/http/org_mcp_parity_handler.go`

---

## 3. Worker MCP Server khác trong repo

| Service | Source Path | Ghi chú |
|---|---|---|
| Camoufox Worker MCP | `omni-core-clean/services/camoufox-worker/mcp_server.py` | MCP server cho browser automation / harvest / social worker (chạy kèm worker). |

---

## 4. Vị trí import cho các tool khác
- **Antigravity (`agy`):** `~/.gemini/config/mcp_config.json` (paste block `mcpServers` ở mục 1.1).
- **Claude Code / Cursor / MCP client hỗ trợ Streamable HTTP:** trỏ URL `http://127.0.0.1:8111/mcp` cho `rem-graph`.
- **File hiện trạng MCP trên máy này:** hiện **chỉ có `rem-graph`** được đăng ký trong cả `/home/hongta/.gemini/config/mcp_config.json` và `/home/hongta/agy-acc2/.gemini/config/mcp_config.json` (chưa có MCP ngoài nào khác trong `~/.claude.json` hay `.mcp.json`).
