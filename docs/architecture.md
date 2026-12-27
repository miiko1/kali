# kali — architecture

A persistent, mostly-idle attack box. The architecture is about persistence and
network position, not services.

## Container layout (verified live)

```
host 192.168.1.50 (canonical live host: 192.168.1.21)
└── docker network: kali_default (bridge)
    └── kali   (container_name + hostname both pinned to "kali")
        image:   kalilinux/kali-rolling (pull_policy: always; live image built 2026-12-20)
        user:    root (uid 0 — verified via docker exec id)
        caps:    NET_ADMIN added; NET_RAW default-on in Docker
        env:     TZ=Australia/Perth (+ image defaults)
        dns:     1.1.1.1, 9.9.9.9 (bypasses LAN resolver by design)
        ports:   2222 -> 22, DEAD (no sshd in image)
        limits:  memory 4G, cpus 2.0 (verified via docker inspect:
                 4294967296 bytes / 2000000000 nano-cpus)
        logging: json-file 10m x 3
        restart: unless-stopped
        tty/stdin: true (interactive exec is the intended UX)
```

## Storage model

| Mount | Type | Survives `docker compose up -d` recreate? |
|---|---|---|
| `/root` | volume `kali_kali-root` | yes |
| `/home` | volume `kali_kali-home` | yes |
| `/work` | bind `./work` in the stack dir | yes (host-side dir) |
| `/usr`, `/etc`, apt state | container layer | **no** |

The split matters: `apt-get install` vanishes on recreate; anything you want kept goes
under `/root` (tools, wordlists, captures, clone repos) or gets scripted in a
re-install line. `/work` is the deliberate host exchange point — verified live and
empty.

## What's actually in the image

Verified on the live container (2026-12-27):

- `Kali GNU/Linux Rolling` (debian-based, `/etc/os-release`).
- **No** nmap, sqlmap, hydra, nikto, gobuster preinstalled — bare base.
- **No** metasploit (`/usr/share` has zero metasploit entries).
- **No** sshd — hence dead 2222.
- Python, perl, gcc toolchain, ncat/socat-class basics come with the base; install the
  rest per job.

## Network position

Bridge network by default: the box NATs out the host, appears as `192.168.1.50` to
targets, and can be reached inbound only on published 2222 (currently dead). With
`NET_ADMIN` it can also:

- reconfigure its own interface (mirror-style sniffs, VLAN tagging via macvlan if you
  add one),
- run VPN clients (WireGuard/OpenVPN) as pivot points,
- iptables NAT/mangle for traffic redirection through the box.

For true L2 games (ARPspoof a whole segment), bridge the container to the LAN with a
macvlan network instead of the default bridge — the compose's `NET_ADMIN` already
covers the interface work inside.

## DNS choice

`1.1.1.1`/`9.9.9.9` are hardcoded in compose. Rationale: the lab's resolver is
Technitium on the LAN; an ops session shouldn't die because the resolver did, and
recon tooling shouldn't leak queries to the LAN DNS. Trade-off: mDNS/`.local` and
Technitium split-horizon names don't resolve from inside the box — use IPs or add
records to `/etc/hosts` per session.

## Resource caps

4 GB / 2 CPUs ceiling (compose `deploy.resources.limits`, honored by Docker Compose v2
without swarm). A hydra brute or a metasploit scan that eats RAM gets OOM-killed
individually; the container restarts (`unless-stopped`) and `/root` survives.

## What this stack does NOT contain

- No sshd, no desktop, no VNC — `docker exec` is the only front door today.
- No preinstalled toolsets — it's a blank Kali, not the full metapackage.
- No scheduled scanning — nothing runs unattended; this is a human-driven box.

## Architecture appendix: lifecycle states

| State | Trigger | What survives |
|---|---|---|
| running (normal) | — | everything |
| stopped | `docker stop kali` | volumes, /work, apt state (layer intact) |
| recreated | `docker compose up -d` after image/config change | /root, /home, /work; **loses apt installs** |
| OOM-killed | tool exceeds 4G | everything except the killed process; auto-restart |
| image rolled | `pull_policy: always` + up | /root, /home, /work; new base OS |
| wiped | volume rm + work clear | nothing |

The recreate path is the one that bites: Kali rolling images rotate fast and
Dockhand redeploys pull fresh, so an `apt-get install` from last week is gone. The
bootstrap-script pattern under `/root` (operations.md) is the standing answer.

## Network topology detail

```
LAN 192.168.1.0/24
  │
  ├─ 192.168.1.50 (docker host)
  │    └─ kali_default bridge (docker-internal, NATed)
  │         └─ kali: targets see 192.168.1.50 as source (host-NATed out)
  │
  └─ targets: .1 gw (OPNsense), .4 NAS (Synology), .6/.121 Technitium DNS, .134 Pelican,
              .136 Radiance/Decepticon, .22 postal, VPS 167.104.103.222
```

- Default bridge = outbound-only visibility. Inbound to the box: only published
  ports (2222, currently dead).
- For L2 presence (ARPspoof the segment, rogue DHCP): macvlan attachment —
  `NET_ADMIN` already covers the in-container interface work.
- DNS hardcoded to 1.1.1.1/9.9.9.9: no Technitium split-horizon, no mDNS from
  inside. Patch `/etc/hosts` per session for LAN names.

## Capability inventory (what NET_ADMIN + defaults actually buy)

| Technique | Works? | Why |
|---|---|---|
| nmap SYN scan, service detection | yes | NET_RAW default in Docker |
| ARPspoof / MitM on-segment | yes (with macvlan) | NET_ADMIN + raw |
| iptables NAT/redirection through box | yes | NET_ADMIN |
| WireGuard/OpenVPN client pivots | yes | NET_ADMIN + tun |
| Responder-style sniffing | yes on attached iface | raw sockets |
| Host-level escapes | n/a | plain container, no special mounts except /work |