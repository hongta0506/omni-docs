# Runbook: Meta Personal Gateway Canary Cutover (`legacy_fbchat` -> `mautrix_meta`)

> Spec: `SPEC-ARCH-META-002` | Issue: `#2373`

## 1. Canary Rollout Procedure (Zero Re-Login)
1. Ensure `omni-meta-gateway` (`services/meta-gateway`, port `50057`) is running with:
   - `META_GATEWAY_SECRET` matching `omni-core`
   - `META_SESSION_MASTER_KEY` (64 hex chars / 32 bytes AES-256-GCM key) persisted in secret store
   - `META_DATA_DIR=/data/meta-gateway` mounted on a persistent volume
2. Start with global default `META_GATEWAY_ENGINE=legacy_fbchat` in `omni-core`.
3. Enable canary for 1–2 test accounts by setting `"meta_gateway_engine": "mautrix_meta"` in `channel_accounts.credentials` (existing encrypted `cookies_json` + `proxy_url` are reused automatically — zero re-login required).
4. Verify for canary accounts:
   - `GET /healthz` on `omni-meta-gateway:50057` returns `200 OK`.
   - Inbound Plaintext & E2EE messages arrive via `meta.inbound.events` with zero duplicate bubbles (`UNIQUE (conversation_id, channel_message_id)`).
   - Outbound text, media, reaction, unsend, mark-read succeed and persist real provider `channel_message_id`.
   - `POST /api/v1/channels/facebook-personal/accounts/{id}/sync-*` returns `202 Accepted` with `jobId` and emits `sync:job-updated` on `org:{tenantId}`.
   - `GET/POST /api/v1/channels/facebook-personal/accounts/{id}/e2ee/*` unlocks Labyrinth keys via `omni-gateway-meta` without logging or persisting raw PIN/recovery codes.
5. Roll back immediately at any time by flipping `META_GATEWAY_ENGINE=legacy_fbchat` (or clearing the per-account `meta_gateway_engine` credential key).

## 2. Full Cutover & Retiring `services/fb-gateway-daemon`
- [ ] All active Facebook Personal accounts migrated to `META_GATEWAY_ENGINE=mautrix_meta` for >= 72 hours with zero DLQ spikes on `meta.inbound.dlq`, `meta.outbound.dlq`, `meta.sync.dlq`.
- [ ] Stop `fb-gateway-daemon` container in `docker-compose.yml` (keep `camoufox-worker` running for Login/noVNC, Posts, Crawlers, Seeding).
- [ ] Remove `services/fb-gateway-daemon` and `internal/channel/infrastructure/facebook/grpc_client.go` in a dedicated cleanup PR.
