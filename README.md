# CTToW (Cloudflare Tunnel to Workers)

[![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/dfbro/CTToW)

Expose private TCP or HTTP/HTTPS services behind a Cloudflare Tunnel on a `*.workers.dev` URL without owning a custom domain.

## How it works

- `TARGET_TYPE=tcp` (or `raw tcp`): upgrades incoming `cloudflared access tcp` WebSocket connections (`101 Switching Protocols`) and bridges binary frames bidirectionally to `env.VPC_NETWORK.connect(TARGET)`.
- `TARGET_TYPE=http` | `https`: reverse-proxies incoming requests (including headers and WebSocket upgrades) to `${TARGET_TYPE}://${TARGET}` via `env.VPC_NETWORK.fetch(...)`.
- `GET /__cttow/health`: probes real upstream connectivity (`VPC_NETWORK.connect()` for `tcp`, `HEAD` `VPC_NETWORK.fetch()` for `http`/`https`, 5s timeout) and returns `200` (`reachable: true`) or `502` (`reachable: false`).

## Setup

1. Edit `wrangler.jsonc`:
   - Set `vpc_networks[0].tunnel_id` to your Cloudflare Tunnel UUID.
   - Set `vars.TARGET` to `host:port` (e.g. `127.0.0.1:5432` or `127.0.0.1:8080`).
   - Set `vars.TARGET_TYPE` to `tcp`, `http`, or `https`.
2. Deploy via the **Deploy to Cloudflare** button above or Wrangler:
   ```bash
   npm install
   npm run deploy
   ```

## Client usage (TCP mode)

```bash
cloudflared access tcp --hostname https://<worker-name>.<subdomain>.workers.dev --url localhost:5432
```
