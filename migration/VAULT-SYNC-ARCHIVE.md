# Vault-sync archive: the contract

Issue #1912. This document is the answer to "what is in the archive, where are my
images, and who produces the next one".

## What the client downloads

`GET /api/v1/migration/vault-sync/download` streams `vault-archive-<tenant>-<unix>.json.gz`:

| Header | Meaning |
|---|---|
| `X-Vault-Checksum` | sha256 of the bytes being streamed; compare it with the `checksum` field of `/status` |
| `X-Vault-Format-Version` | `format_version` inside the document |
| `X-Vault-Includes-Media` | `false` today: the archive carries paths, not pixels |

Inside the gzip:

```json
{
  "format_version": 1,
  "includes_media": false,
  "generated_at": "2026-11-20T09:30:00Z",
  "tenant_id": "…",
  "total_messages": 12034,
  "media_count": 4211,
  "media_manifest": "/api/v1/migration/vault-sync/media/manifest",
  "messages": [
    { "id": "…", "conversation_id": "…", "sender_type": "user", "content_type": "image",
      "content": "…", "media_path": "media/zalo_123.jpg", "sent_at": "…", "status": "sent" }
  ]
}
```

**The contract is a manifest, not a bag of bytes.** Media is *not* embedded: on the live
database 7 973 of 8 005 attachment URLs point into this deployment and the rest are
external CDNs. Inlining them would make a 100k-message tenant a multi-gigabyte gzip and a
memory spike on both ends, so the archive carries `media_path` (core-relative, e.g.
`media/zalo_123.jpg`) or `media_url` (external, the client fetches it directly).

## How the client gets the images

1. `GET /api/v1/migration/vault-sync/media/manifest` (bearer token as usual) returns one
   entry per media file of the **pending** export, each with a signed URL and its expiry.
2. `GET /api/v1/migration/vault-sync/media/{token}` streams the file.

The token is `base64url({p: path, e: exp}).hmac_sha256(body)`, valid for
`30 minutes` by default. No bearer token appears in a URL, and an expired or edited link
answers `410`/`401` instead of leaking a file. The signing key is
`VAULT_MEDIA_SIGNING_KEY`, or a key derived from `JWT_SECRET` when unset — deriving rather
than reusing means a leaked media link cannot be turned into a session.

## Who produces the archive

`vaultsync.Scheduler` inside the API process, every `VAULT_SYNC_REFRESH_INTERVAL`
(default `6h`, `off` disables it), plus `POST /api/v1/migration/vault-sync/generate` for an
operator who does not want to wait for the tick. Each run logs one line:

```
vault-sync producer run finished users=14 generated=14 failed=0 duration_ms=…
```

The ETL binary wrote `user_vault_sync_states` once, in October; that is how a client ended
up asking for a fresh export and receiving a 404.

## Invariants

1. **Write, verify, then mark ready.** The exporter writes to
   `VAULT_SYNC_STORAGE_DIR` (default `/data/vault-sync`, a durable volume), re-reads the
   file, re-computes sha256 and compares it with what it will store. Only then does a row
   become `ready`. A failure at any step records `status='failed'` with the reason and the
   timestamp.
2. **One row per user.** `SaveState` updates the newest row with a `NULL` channel account
   and flips older `ready` rows to `superseded`. The ETL's
   `ON CONFLICT (tenant_id, user_id, channel_account_id)` never fired for `NULL` accounts
   (NULLs do not conflict), which is how 549 distinct "ready" rows accumulated for one
   tenant.
3. **`/status` never says `none` for a failure.** It answers `ready` (with checksum and
   sizes), `failed` (with `reason` and `failed_at`), `completed`, or `none` only when the
   user has no row at all.
4. **A missing file is not a pending export.** `Service.Pending` stats the path, marks the
   row failed with a reason, and reports "nothing to migrate".

## Operational notes

- `VAULT_SYNC_STORAGE_DIR` must be a mounted volume. If the container is recreated without
  it, every row still says `ready` until the next tick rewrites it — which is exactly the
  class of bug this issue is about, so do not run the API with an ephemeral directory.
- Retention: nothing prunes old archives yet. `superseded` rows are the natural candidates;
  the files stay until an operator removes them.
- Rotating `VAULT_MEDIA_SIGNING_KEY` invalidates outstanding media links (they answer
  `401`); clients re-request the manifest. Rotating `JWT_SECRET` invalidates them too when
  the key is derived from it.
