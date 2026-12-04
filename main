# homelab

A small home server I built on a spare laptop to learn Linux, networking and Docker. It runs Pi-hole as a private DNS filter, and I manage it remotely over Tailscale.

I live on a network I don't control, so the main goal was simple: nothing on the server should be reachable by other devices on the local network. Everything goes through Tailscale, and the laptop's firewall refuses anything else.

## Hardware and OS

- ASUS VivoBook, Intel i3-1005G1, 4 GB RAM, 128 GB NVMe
- Debian 13, no desktop environment (headless, managed over SSH)
- Full-disk encryption (LUKS)
- Runs with the lid closed, battery charge capped at 80%

## What it does

- **Tailscale** connects my PC, second laptop and two phones to the server. No ports are forwarded on the router.
- **Pi-hole** (Docker Compose) blocks ad, tracker and known malware domains for my devices only. Its ports are bound to the Tailscale address, so other people on the network never touch it, and the router's DNS is unchanged.
- **Tailscale DNS override** sends my devices' lookups to Pi-hole, including on mobile data.
- Upstream DNS: [Cloudflare 1.1.1.2 / 1.0.0.2, the malware-filtering resolvers] (opted not to use Quad9 for performance tradeoff)
- Blocklists: StevenBlack's hosts list

## Security setup

- UFW: deny all incoming, allow only on the `tailscale0` interface
- SSH: key-only login, password authentication disabled
- Unattended security updates
- Secrets live in a `.env` file that is not in this repo

## Repo layout

```
homelab/
├── docs/
│   ├── setup-log.md          what I did, in order
│   ├── troubleshooting.md    what broke and how I fixed it
│   └── architecture.md       how the pieces connect
├── pihole/
│   ├── docker-compose.yml
│   └── .env.example
└── system/
    ├── battery-limit.service
    └── docker-tailscale-wait.conf
```

## Things that went wrong

- **The installer couldn't see the internal drive.** The BIOS had the storage controller in Intel RST/RAID mode. Switching it to AHCI fixed it.
- **Pi-hole didn't come back after a reboot.** Docker started before Tailscale had its address, so the container couldn't bind its ports. I added a systemd override so Docker waits for Tailscale.
- **SSH key login kept asking for a password.** Piping the key over SSH from PowerShell didn't work for me, so I pasted the public key into `authorized_keys` by hand.
- **Wi-Fi after a network change.** The interface name was different from what I assumed, which I found with `ip -br addr`.

Full details are in `docs/troubleshooting.md`.

## What I learned

- How DNS filtering works, and why it can't block ads that are stitched into video streams
- How Docker's published ports interact with a firewall
- Why separate SSH keys per device are better than sharing one
- That an encrypted server needs someone at the keyboard after every power cut

## Planned

- Unbound as a local recursive resolver
- Vaultwarden and Uptime Kuma
