# Architecture

Everything runs through Tailscale. The house network is treated as untrusted, so the server never talks to it except to reach the internet.

```
 PC ─────────┐
 Laptop 2 ───┼──── Tailscale (encrypted) ────► Server (Debian, 100.x.x.x)
 Phone 1 ────┤
 PC 2 ───────┤
 Phone 2 ────┘                                   ├─ SSH: key-only
                                                 └─ Docker
                                                     └─ Pi-hole
                                                        (DNS 53, web UI 8080,
                                                         bound to the Tailscale IP)
                                                          │
                                                          ▼
                                             Upstream DNS (Cloudflare 1.1.1.2 / 1.0.0.2)
```

## How a lookup works

1. A device asks for a domain. Tailscale's DNS override sends the question to Pi-hole over the tunnel.
2. Pi-hole checks its blocklists. Blocked domains get a dead answer (0.0.0.0).
3. Anything else is forwarded to the upstream resolver and cached.

## Design decisions

- **No router changes.** Only devices on my Tailscale account use Pi-hole, so other people on the network are unaffected.
- **Ports bound to the Tailscale IP.** Docker publishes container ports ahead of UFW's rules, so binding to the Tailscale address is what keeps them off the LAN.
- **No port forwarding.** Nothing is exposed to the internet.
- **Encrypted disk.** A stolen laptop gives up nothing, at the cost of typing the passphrase after every reboot.

## Limits

- DNS filtering can't block ads stitched into video streams (YouTube, Twitch, Hulu).
- If the server is off, devices using the DNS override lose name resolution until the override is disabled.
