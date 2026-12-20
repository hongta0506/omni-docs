# Remote SSH Browser Worker Node (Camoufox + noVNC)

When `omni-core` runs on a host without a local `omni/camoufox-worker:latest` image (for example, local dev Mac/Linux workstations) or needs additional browser capacity, browser login sessions can be scheduled onto a remote Docker host over hardened SSH (`BatchMode=yes`, `StrictHostKeyChecking=yes`, pinned `UserKnownHostsFile`) and streamed back to the CRM over an SSH `-L` loopback tunnel.

## 1. Prerequisites on the Remote Server (e.g. `45.32.102.251`)

1. Verify `omni/camoufox-worker:latest` exists on the remote Docker daemon:
   ```bash
   docker image inspect omni/camoufox-worker:latest >/dev/null && echo OK
   ```
2. Ensure enough headroom (RAM reserved = `2 GiB`, minimum login free disk > `5 GiB`, disk usage below `BROWSER_MAX_DISK_USED_PCT`, default `90%`).

## 2. Pin Host Keys & Prepare SSH Directory

1. Create or reuse an SSH directory on the `omni-core` host containing:
   - `known_hosts` with the remote server host key (`ssh-keyscan -H 45.32.102.251 >> ~/.ssh/known_hosts`)
   - Private key referenced by `identity_file` (e.g. `id_ed25519`, permissions `0600`)

## 3. Configure `.env`

Set `OMNI_BROWSER_UNIX_SOCKET=` (empty) to disable `local-unix`, or leave `/var/run/docker.sock` to keep both (the scheduler automatically skips any node whose `workerImageMissing` is `true`):

```dotenv
OMNI_BROWSER_SSH_DIR=/home/hongta/.ssh
OMNI_BROWSER_UNIX_SOCKET=
OMNI_BROWSER_NODES_JSON=[{"node_id":"posedius-251","host":"45.32.102.251","user":"root","known_hosts_file":"/etc/omni/ssh/known_hosts","identity_file":"/etc/omni/ssh/id_ed25519"}]
```

## 4. Build & Start `omni-core`

```bash
docker compose -f docker-compose.yml -f deploy/docker-compose.browser-ssh.yml up -d --build omni-core
```

## 5. Verification

1. Confirm OpenSSH client and SSH probe work from inside `omni-core`:
   ```bash
   docker exec omni-core which ssh
   docker exec omni-core ssh -o BatchMode=yes -o StrictHostKeyChecking=yes \
     -o UserKnownHostsFile=/etc/omni/ssh/known_hosts -i /etc/omni/ssh/id_ed25519 \
     -o IdentitiesOnly=yes root@45.32.102.251 'docker image inspect omni/camoufox-worker:latest >/dev/null && echo OK'
   ```
2. Query `GET /api/v1/channel/browser/nodes` — `posedius-251` should report `"healthy": true` and `"workerImageMissing": false`.
3. When starting a login session (`POST /api/v1/channel/browser/login-sessions`), `omni-core` publishes a loopback port on the remote node, opens an `ssh -N -L 127.0.0.1:<localPort>:127.0.0.1:<remotePort>` tunnel, and proxies noVNC WebSocket traffic through `127.0.0.1:<localPort>`.
