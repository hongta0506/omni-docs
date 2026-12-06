# AI Agent & Knowledge Bounded Context (`internal/aiagent`)

> Bounded Context phụ trách Quản trị Cấu hình AI Agents, Quản lý Nhà cung cấp mô hình (GoClaw Providers: OpenAI, DeepSeek, Claude, v.v.), Kho tri thức RAG (Knowledge Bases & Documents), Company Profiles, và Radar Giám Sát Bất Thường (Ops Radar).

---

## 1. Thông Tin Quy Chuẩn

| Mục | Giá trị |
|---|---|
| **Package Go** | `omni-core/internal/aiagent` |
| **Tổng số Endpoints** | **65** (AI Agents 20, Providers 15, Knowledge Base 18, Ops Radar 12) |
| **Aggregate Roots** | `AIAgent`, `AIProvider`, `KnowledgeBase`, `RadarAlert` |
| **Entities con** | `KnowledgeDocument`, `DocumentChunk`, `AgentSkill`, `RadarMetric` |
| **Value Objects** | `ModelConfigVO` (Temperature, MaxTokens), `EmbeddingVector`, `HandoffCondition` |
| **Giao thức** | Connect-RPC (`aiagent.v1.AIAgentService`, `goso.v1.GOSOCRMConnectorService`), MCP Streamable HTTP (`POST /mcp/v1`), REST (`/api/v1/ai-agents/*`, `/api/v1/ai/copilot/*`, `/api/v1/goclaw-providers/*`, `/api/v1/ops-radar/*`) |

---

## 2. Tài Liệu Thành Phần

| Tài liệu | Mô tả |
|---|---|
| [`specs/UNIFIED-CRM-MCP-FULL-SYSTEM-SPEC.md`](./specs/UNIFIED-CRM-MCP-FULL-SYSTEM-SPEC.md) | **Đặc tả chuẩn toàn hệ thống (`SPEC-ARCH-MCP-FULL-001`)**: Unified CRM MCP Server (Dual Transport HTTP/Connect-RPC), 98 MCP Tools cho 10 BCs, 10 Resources, 6 Prompts, Bảo mật RBAC/HITL L1 & Hợp đồng GoSO ↔ Copilot Chat UI. |
| [`api-mapping.md`](./api-mapping.md) | Bảng ánh xạ API thống nhất (65 routes): AI Agents, GoClaw Providers, Knowledge Base & Ops Radar. |
| [`legacy-mapping/mapping-ai-agent-and-goclaw-bridge.md`](./legacy-mapping/mapping-ai-agent-and-goclaw-bridge.md) | *(Legacy)* Đối soát endpoints AI Agents & GoClaw Providers bridge giai đoạn chuyển đổi. |
| [`repository-port.md`](./repository-port.md) | Đặc tả Interface Repository tầng Domain & Bun ORM queries. |
| [`clef-decision-engine-spec.md`](./clef-decision-engine-spec.md) | Đặc tả Clef Decision Engine phân loại & định tuyến phản hồi. |
| [`specs/AGENT-HANDS-MCP-SERVICE-API-SPEC.md`](./specs/AGENT-HANDS-MCP-SERVICE-API-SPEC.md) | Đặc tả Agent Hands MCP tools & approvals. |
| [`specs/AI-COPILOT-FLOATING-WIDGET-AND-AGENT-SELECTION-SPEC.md`](./specs/AI-COPILOT-FLOATING-WIDGET-AND-AGENT-SELECTION-SPEC.md) | Floating AI Copilot Widget & lựa chọn Agent. |
| [`specs/AI-COPILOT-NEXTJS-CHAT-UI-DESIGN-SPEC.md`](./specs/AI-COPILOT-NEXTJS-CHAT-UI-DESIGN-SPEC.md) | **Đặc tả Thiết kế UI/UX (`SPEC-UI-COPILOT-NEXT-001`)**: Stonekitlabs Light Theme, Mockups trực quan, Tailwind v4 Tokens, Split Component `< 350L` & Handoff `#795` / `#278`. |
| [`specs/AI-INBOUND-DEBOUNCE-AND-PROACTIVE-ENGAGEMENT-SPEC.md`](./specs/AI-INBOUND-DEBOUNCE-AND-PROACTIVE-ENGAGEMENT-SPEC.md) | Đặc tả `SPEC-ARCH-AIA-003` Inbound Debounce Buffer & Proactive Re-engagement. |
| [`specs/COPILOT-RAG-GUIDE-AND-AUTOMATION-ACTION-HARNESS-SPEC.md`](./specs/COPILOT-RAG-GUIDE-AND-AUTOMATION-ACTION-HARNESS-SPEC.md) | Đặc tả `SPEC-AI-COPILOT-003` RAG hướng dẫn sử dụng & Action Harness. |
| [`specs/AI-TRANSLATION-REPLY-FLOW.md`](./specs/AI-TRANSLATION-REPLY-FLOW.md) | Luồng dịch tự động tin nhắn & gợi ý trả lời đa ngôn ngữ. |
| [`specs/GOSO-OMNICORE-DUAL-TRANSPORT-SPEC.md`](./specs/GOSO-OMNICORE-DUAL-TRANSPORT-SPEC.md) / [`GOSO-BRIDGE-WEBHOOK-CONTRACT-SPEC.md`](./specs/GOSO-BRIDGE-WEBHOOK-CONTRACT-SPEC.md) / [`GOSO-AGENT-MIGRATION-PARITY-PLAN.md`](./specs/GOSO-AGENT-MIGRATION-PARITY-PLAN.md) / [`GOSO-AI-AGENT-SDLC-USECASE-FLOW-SPEC.md`](./specs/GOSO-AI-AGENT-SDLC-USECASE-FLOW-SPEC.md) / [`FRONTEND-GOSO-AI-AGENT-UI-SPEC.md`](./specs/FRONTEND-GOSO-AI-AGENT-UI-SPEC.md) | Bộ đặc tả kiến trúc cầu nối GoSO, Dual-Transport gRPC/HTTP, parity migration & UI. |
| [`usecase-pluggable-ai-harness-and-swarm.md`](./usecase-pluggable-ai-harness-and-swarm.md) | **Đặc tả Pluggable AI Harness & Multi-Agent Swarm**: Chuẩn hóa Port suy luận, OpenAI-compatible Adapter, bầy Agent chuyên trách, Tool Calling liên BC và Safety Gates (Copilot vs Hands-Free). |
| [`usecases.md`](./usecases.md) | Đặc tả Use Cases & BDD Scenarios (Given-When-Then): RAG Tenant Isolation, Circuit Breaker Fallback, Safe Handoff, Token Spike Alert, Swarm Router & Tool Calling. |
| [`workflows.md`](./workflows.md) | Sơ đồ luồng nghiệp vụ Mermaid: Sequence RAG Search & LLM Fallback, Swarm Router Tool Execution, State Machine Safe Human Handoff, Flowchart Ops Radar Anomaly, Class Diagram Harness Port. |
| [`test-matrix.md`](./test-matrix.md) | Ma trận kiểm thử: RAG accuracy, Boundary cách ly Tenant vector, Chuyển mạch trạng thái Circuit Breaker và Stress chunking. |


---

## 3. Invariants & Nghiệp Vụ Cốt Lõi

1. **Provider Fallback & Circuit Breaker**:
   - Nếu primary LLM provider (ví dụ DeepSeek) gặp timeout > 5s hoặc trả về 5xx, tự động chuyển luồng sang fallback provider (ví dụ OpenAI) với rate limit tương ứng.
2. **Safe Agent Handoff**:
   - Khi phát hiện khách hàng có sentiment tiêu cực hoặc yêu cầu gặp nhân viên tư vấn, AI Agent bắt buộc gán cờ `HandoffRequested = true` và dừng can thiệp tự động cho đến khi Agent con người giải phóng.
3. **RAG Knowledge Embedding Boundary**:
   - Mọi tài liệu upload vào Knowledge Base phải được kiểm tra tenant isolation; các chunk vector được đánh dấu tenant metadata để không bao giờ bị rò rỉ dữ liệu giữa các doanh nghiệp.

---

## 4. Thành Phần Dùng Chung & Phụ Thuộc (Shared & Dependencies)

### 4.1 Thành phần dùng chung nội bộ (Internal BC Common)
- `internal/aiagent/domain/errors.go`: Sentinel errors (`ErrAgentNotFound`, `ErrProviderTimeout`, `ErrKnowledgeChunkingFailed`, `ErrHandoffFailed`).
- `internal/aiagent/application/common/`:
  - `prompt_builder.go`: Tiện ích dựng prompt system & context injection nội bộ.
  - `chunker.go`: Bộ băm nhỏ văn bản (chunking) và đếm token cho RAG.
  - `pagination.go`: AIAgentFilter, ProviderFilter, KnowledgeFilter DTOs.
- `internal/aiagent/interfaces/stream/`: SSE streaming handler phục vụ truyền tải token AI realtime.

### 4.2 Thành phần phụ thuộc dùng chung toàn hệ thống (Cross-BC Shared Kernel)
- `pkg/context/`: TenantID, UserID context extraction.
- `pkg/events/`: Publish Domain Events (`AIHandoffTriggeredEvent`, `RadarAnomalyDetectedEvent`). Lắng nghe `MessageReceivedEvent` (Conversation BC) để AI tự động suy luận và sinh câu trả lời.
- `pkg/pagination/`: PageRequest, PageResponse chuẩn hóa.
- `pkg/errors/`: System error codes & HTTP/RPC status mapper.

