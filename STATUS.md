# VPS status — 2.24.202.144

Checked: 2026-08-19 02:14 UTC from a remote probe (no guest-OS login).

The host is **up**. SSH on port 22 is reachable, but the root password supplied for this check was **rejected**. Guest metrics (CPU, RAM, disk, running processes) could not be collected. Reset the root password in Hostinger hPanel if it was changed, then switch to SSH keys.

## Identity

| Field | Value |
| --- | --- |
| IPv4 | `2.24.202.144` |
| PTR / hostname | `srv1804702.hstgr.cloud` |
| IPv6 (DNS) | `2a02:4780:75:8abb::1` (not reachable from this checker) |
| Provider | Hostinger International Limited (`AS47583`) |
| Geo (IP) | Boston, Massachusetts, US |
| OS hint | Ubuntu (OpenSSH `9.6p1 Ubuntu-3ubuntu13.18`, nginx `1.24.0 (Ubuntu)`) |

Ping: 4/4 replies, ~13 ms RTT, 0% loss (duplicate ICMP replies observed).

## Services that responded

These ports returned a real application (TCP “open on every port” is **not** trustworthy from this network; random ports to other hosts also appeared open).

| Port | What answered |
| --- | --- |
| 22/tcp | OpenSSH 9.6p1. Auth methods: `publickey,password`. Password login as `root` failed with the provided credential. |
| 80/tcp | nginx 1.24.0 — **JEFF NETWORK SERVICE** / **JM VPN — Ops Panel** (ISP billing + network ops UI) |
| 443/tcp | SoftEther VPN Server (HTTP 202 landing page, self-signed TLS) |
| 992/tcp | SoftEther VPN Server (same TLS cert / landing page) |
| 1194/tcp | SoftEther VPN Server (same) |
| 5555/tcp | SoftEther VPN Server (same) |

HTTP `:80` paths:

- `GET /` — 200, large ops dashboard (`JM VPN — Ops Panel`)
- `/login` and `/vpn/` — JM VPN public access portal
- `/register` — public account registration
- `/dashboard` — 302 to `/login` when unauthenticated
- `/api/*` billing/ops JSON — **401 login required** (customers, KPIs, map, users)
- `/api/auth/me` — `{"ok":true,"user":null,"defaultPassword":false}` (session empty; default-password flag is false)

HTTPS `:443` paths:

- `/` — SoftEther VPN Server / Bridge landing page
- `/admin/` and `/api/` — SoftEther HTML5 admin console and JSON-RPC (**401**, HTTP Basic)

TLS on SoftEther: **self-signed**, CN=`2.24.202.144`, `notBefore=2026-07-04`, `notAfter=2037-12-31`. Browsers will warn.

## Security notes

Do not store server passwords in git or chat. Rotate any password that was pasted into this agent conversation.

1. **SSH password rejected** — either the password is wrong, root password auth is restricted in `sshd`, or Hostinger is using a different credential than the one sent here. Use hPanel → VPS → Reset root password, then install an SSH key and set `PasswordAuthentication no`.
2. **Ops panel is HTTP-only** — the billing/MikroTik/customer UI is on port 80. Port 443 is SoftEther, not nginx, so the panel has no TLS. Credentials and customer data can be sniffed on the path. Put nginx on HTTPS (separate port, or a reverse proxy with SNI) and redirect HTTP to HTTPS.
3. **SoftEther admin API is public** — `/admin/` and `/api/` are reachable from the internet. The landing page advertises user `administrator` and an empty default password. Confirm a strong server password is set in SoftEther Manager. If the web API is unused, set `bool DisableJsonRpcWebApi` to `true` in `vpn_server.config` and restart the daemon. Restrict management ports to trusted IPs.
4. **Public `/register`** — anyone can open a JM VPN registration page. Disable it if this is a private ISP, not a self-serve product.
5. **This IP is in a public GitHub README** — treat the address as known. Do not commit credentials, VPN configs, or customer exports here.

## Out of scope (needs working SSH or Hostinger API)

- CPU / RAM / disk / load
- `apt` updates, fail2ban, ufw/nftables rules
- SoftEther hub list, user count, `vpn_server.config`
- nginx vhost files and app process (Node/Python/etc.)
- Grafana / Hostinger metrics (those MCPs are not authenticated in this environment)
