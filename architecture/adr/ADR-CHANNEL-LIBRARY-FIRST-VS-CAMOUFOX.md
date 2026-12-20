# ADR: Library-First Policy vs. Camoufox Browser Worker

- **Status:** Accepted (2026-12-13)
- **Scope:** `omni-core`, `services/meta-gateway`, `services/camoufox-worker`, `omni-web-next`

## Context

Camoufox browser containers consume ~300–500 MB RAM per instance and incur 10–30 seconds of cold-start latency. Using Camoufox for operations that are already supported by native protocol libraries degrades throughput, increases proxy/compute costs, and introduces brittle DOM dependencies.

## Decision (Mandatory Rule)

**Always implement channel operations using the native protocol library first. NEVER route an operation through Camoufox when a library supports it.**

### Capability & Routing Matrix

| Capability | Native Library / Protocol | Use Camoufox? | Notes |
|---|---|---|---|
| Zalo Personal (DM, Group, Members, Scan) | `zca` / Zalo Gateway | **NO** | Native gateway + queue |
| Telegram Personal (DM, Basic Group, Supergroup, Broadcast Channel Scan) | `gotd/td` MTProto (`MessagesGetFullChat`, `ChannelsGetParticipants`) | **NO** | Native MTProto; return `403` on `CHAT_ADMIN_REQUIRED` |
| WhatsApp Personal (DM, Group, Members, Scan) | `whatsmeow` | **NO** | Native protocol + queue |
| LINE Personal (DM, Group, Members, Scan) | `CHRLINE` (`omni-gateway-line`) | **NO** | Native gateway + queue |
| Messenger DM & Group Chat Members | `mautrix-meta` (`LSAddParticipantIdToGroupThread`, `FetchAdditionalThreadData`) | **NO** | Served via `meta-gateway` gRPC & `/api/v1/conversations/{id}/members` |
| Messenger Community Chat Members | `mautrix-meta` (`socket.FetchCommunityMemberList`) | **NO** | Native LightSpeed paginated cursor (`community_id` + `thread_key`) |
| Instagram DM & DM Group Members | `mautrix-meta` (Instagram Direct `participants`) | **NO** | Served via `meta-gateway` gRPC & `/api/v1/conversations/{id}/members` |
| Facebook Web Community Group (`/groups/{id}`: Posts, Comments, React, Join, Web Group Members) | None (`mautrix-meta` covers Messenger/IG Direct only, not Facebook Web Groups) | **YES (via NSQ Queue ONLY)** | Must execute asynchronously through NSQ queue + rate limiter + circuit breaker |
| Interactive Login / Checkpoint / E2EE PIN Recovery | None | **YES (ephemeral worker)** | Login Bridge + noVNC fallback; container destroyed immediately after auth |

## Consequences

1. Any PR proposing a Camoufox tool for an operation already available in `mautrix-meta`, `gotd/td`, `whatsmeow`, `CHRLINE`, or `zca` MUST be rejected in review.
2. All Camoufox crawling/seeding actions (`fb_crawl_posts`, `fb_crawl_comments`, `fb_publish_group_post`, `fb_join_group`, `fb_crawl_group_members`) MUST be dispatched asynchronously via NSQ queues — never blocking HTTP handlers.
