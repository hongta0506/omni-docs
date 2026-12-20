# WebSocket origins — why live chat returns 403

## The symptom

```
WebSocket connection to 'wss://api-crmlocal.stonekitlabs.com/socket.io/?EIO=4&transport=websocket' failed:
  Error during WebSocket handshake: Unexpected response code: 403
```

Messages still arrive, slowly, because the client falls back to HTTP polling. Nothing in the
page reports an error, so this looks like "the chat is a bit laggy" for as long as you let it.

The 403 is ours, not the edge's:

```
request Origin "pinnamphuong.stonekitlabs.com" is not authorized for Host "api-crmlocal.stonekitlabs.com"
```

## Why it happens

`pkg/httpserver/wsorigin.go` reads `WS_ALLOWED_ORIGINS`. Empty means **same-origin only**: the
websocket library compares the request `Origin` against the request `Host`. A front-end served
from any other host is cross-origin, including `http://localhost:3210` in development.

Both hubs use the same list, so a missing value disables the socket in both places:

- `internal/channel/interfaces/ws/socketio_hub.go` — `/socket.io/`, what the browser client opens
- `internal/conversation/interfaces/ws/takeover_ws_hub.go` — the takeover channel

`GOSO_WS_ORIGINS` is a different variable for a different service. Setting it changes nothing here.

## The fix

Set the allowlist on `omni-core` and **recreate** the container. Values are read at
startup — no hot reload.

```yaml
environment:
  - WS_ALLOWED_ORIGINS=pinnamphuong.stonekitlabs.com,crmlocal.stonekitlabs.com,dshlocal.stonekitlabs.com,localhost:3210
```

**Recreate, do not restart.** Compose freezes the environment at container creation, so
`docker compose restart` keeps the old value forever while the compose file says otherwise.
That is the second half of why #1853 read as fixed and was not (#1911): the code change
shipped, the environment never did.

```bash
docker compose up -d --force-recreate omni-core
docker exec omni-core printenv WS_ALLOWED_ORIGINS   # must be non-empty
```

Startup now says what is in force, once per process:

```
level=INFO msg="ws origin allowlist" allowed=[pinnamphuong.stonekitlabs.com] same_origin_only=false env=production
```

An empty list **outside production** logs `WARN` instead, naming the consequence, because in
development that state is a misconfiguration rather than a decision. In production an empty
list stays `INFO`: same-origin only is a legitimate posture there, and it is the operator's
call, not a warning to growl at.

Rejected origins are rate-limited to one line per minute per origin with a running count, so
a broken front-end is visible without 3 550 identical lines in six hours:

```
level=WARN msg="ws handshake rejected: origin is not in WS_ALLOWED_ORIGINS, so the client falls back to polling and the page keeps looking healthy" origin=crmlocal.stonekitlabs.com rejected_total=812 window=1m0s
```

Every accepted shape means the same thing: `https://app.example.com`, `app.example.com`,
`https://app.example.com/`, `https://app.example.com/some/route`. Schemes, paths and trailing
slashes are stripped, hosts are lower-cased, duplicates collapse.

`*` is **dropped, not honoured**. An entry that turns the check off is the one mistake this
parse exists to make impossible.

## Verifying it, per host

Trust the handshake, not the console. This is the post-deploy check, so it **fails** on
anything but `101` instead of printing numbers someone has to interpret:

```bash
#!/usr/bin/env bash
# Fails on 403. Run after every deploy that touches WS_ALLOWED_ORIGINS or the socket code.
set -euo pipefail
URL=https://api-crmlocal.stonekitlabs.com/socket.io/?EIO=4\&transport=websocket

check() { # check <origin|""> <label>
  local origin="$1" label="$2" code
  if [ -z "$origin" ]; then
    code=$(curl -s -o /dev/null -w '%{http_code}' --http1.1 \
      -H 'Connection: Upgrade' -H 'Upgrade: websocket' \
      -H 'Sec-WebSocket-Version: 13' -H 'Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==' \
      "$URL")
  else
    code=$(curl -s -o /dev/null -w '%{http_code}' --http1.1 \
      -H 'Connection: Upgrade' -H 'Upgrade: websocket' \
      -H 'Sec-WebSocket-Version: 13' -H 'Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==' \
      -H "Origin: https://$origin" \
      "$URL")
  fi
  printf '%-46s %s\n' "$label" "$code"
  [ "$code" = 101 ] || { echo "FAIL: $label expected 101, got $code" >&2; return 1; }
}

check crmlocal.stonekitlabs.com     "allowlisted front-end host"
check api-crmlocal.stonekitlabs.com "API own host (same-origin)"
check ""                            "no Origin header (non-browser)"
```

And one negative control, which must stay behind:

```bash
code=$(curl -s -o /dev/null -w '%{http_code}' --http1.1 \
  -H 'Connection: Upgrade' -H 'Upgrade: websocket' \
  -H 'Sec-WebSocket-Version: 13' -H 'Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==' \
  -H "Origin: https://evil.example.com" "$URL")
[ "$code" = 403 ] || { echo "FAIL: unlisted origin expected 403, got $code" >&2; exit 1; }
```

The table the script encodes, for the reader who wants the shape rather than the command:

| Check | Expect |
|---|---|
| allowlisted front-end host | `101` |
| API's own host (same-origin pages) | `101` |
| no `Origin` header (non-browser clients, probes) | `101` |
| a host that is **not** on the list | `403` — proves the list narrows instead of disappearing |

The first three fail the deploy. The fourth fails it too: a `101` for an unlisted origin means the
check stopped narrowing, which is worse than the 403 it replaced.
