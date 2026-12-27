# kali

A persistent [Kali Linux](https://kali.org) rolling container for on-demand security
testing: recon, exploitation, and tool evaluation against the homelab and anything else
you're authorized to point it at. Not a scheduled service — the container runs
permanently but idle, and you drop into it when you need a attack box.

Deployment mode: a Docker Compose stack named `kali` managed by **Dockhand** (stack
`Prod`) on the Docker host. The live container **is running** (verified: `kali`, image
`kalilinux/kali-rolling`, up for days, zero tools installed, `/work` empty) — it exists
as a warm, persistent box, accessed via `docker exec`, not via any published service.

The base image is deliberately bare: no sshd, no preinstalled pentest tooling (verified:
no nmap/sqlmap/hydra/nikto/gobuster, no metasploit). You install what a job needs;
`kali-root` and `kali-home` volumes make installs and loot persist across container
recreation.

Everything below was verified against the live stack on 2026-12-27.

## Stack

| Service | Image pin | Notes |
|---|---|---|
| `kali` | `kalilinux/kali-rolling` (moving tag; live image built 2026-12-20, `pull_policy: always`) | Container name `kali`, hostname `kali`. Runs as root. `NET_ADMIN` capability. No sshd in the image — port `2222:22` is published but dead until you provision SSH (see below). Memory cap 4G, CPU cap 2.0. |

## Architecture

```
  you ── docker exec -it kali bash ──┐
                                     v
  +----------------------------------------------+
  |  docker network "kali_default"               |
  |                                              |
  |  kali (kalilinux/kali-rolling)               |
  |    root shell, NET_ADMIN, no sshd            |
  |    dns: 1.1.1.1, 9.9.9.9                    |
  |    |                                        |
  |    +-- kali-root   -> /root   (dotfiles,     |
  |    |                 installs, loot persist) |
  |    +-- kali-home   -> /home   (user homes)   |
  |    +-- ./work      -> /work   (host<->box    |
  |                           file exchange)     |
  |                                              |
  |  ports: 2222->22 (dead w/o sshd)             |
  +----------------------------------------------+
        |
        v  NET_ADMIN: iface config, iptables, VPN clients,
           ARPspoof/PoC-in-the-network straight from the box
```

- **Public URL:** none. No service to expose; the interaction surface is `docker exec`
  on the Docker host (canonical `192.168.1.21`, scrub address `192.168.1.50`).
- **Ports:** `2222:22` published, **dead** — the rolling image ships no sshd. Either
  use `docker exec`, or provision SSH inside the container (recipe below) and connect
  to `192.168.1.50:2222`.
- **Volumes:**

| Volume (live name) | Mount | Purpose |
|---|---|---|
| `kali_kali-root` | `/root` | root's dotfiles, installed tooling's state, captures, loot. Persists across recreates. |
| `kali_kali-home` | `/home` | any non-root user homes. |
| (bind) `./work` | `/work` | Host↔container exchange dir in the stack directory. Verified live: empty. |

- **Capabilities:** `NET_ADMIN` (compose `cap_add`). `NET_RAW` is on by default in
  Docker, so packet crafting (scapy, hping3, spoofed ARP) works out of the box.
- **DNS:** `1.1.1.1` + `9.9.9.9` hardcoded so the box resolves even if the LAN resolver
  (Technitium) is down or you're VPN'd elsewhere.
- **Logging:** json-file, 10m × 3 — bounded so a chatty tool can't fill the host disk.

## Prerequisites

- Docker Engine with the Compose plugin; Dockhand for the production deploy (plain
  `docker compose up -d` is identical).
- ~150 MB for the base image; add gigabytes per toolset you install (metasploit is
  ~2 GB — install into the persistent `/root`, not per-session).
- Authorization: point this at systems you own or have written permission to test.

## Setup from scratch

### Directory layout

The deploy directory (live: `/var/lib/docker/volumes/miko_dockhand_data/_data/stacks/Prod/kali/`)
contains exactly this repo's files plus the exchange dir:

```
kali/
├── compose.yaml    # this repo, verbatim
├── LICENSE
├── .gitignore
└── work/           # bind-mounted at /work — host<->container drops
```

### Secrets (.env)

None. The stack has no variables; Dockhand materializes an effectively empty
`.env.dockhand` (header comment only). If you provision SSH with a password, keep it
out of the repo — set it inside the running container or via a local untracked file.

### Compose file

Identical to [`compose.yaml`](compose.yaml):

```yaml
name: kali

volumes:
  kali-root:
    driver: local
  kali-home:
    driver: local

services:
  kali:
    image: kalilinux/kali-rolling
    container_name: kali
    hostname: kali
    pull_policy: always            # rolling tag moves fast; refresh on `docker compose up`
    restart: unless-stopped
    stdin_open: true
    tty: true

    environment:
      TZ: Australia/Perth

    volumes:
      - kali-root:/root            # persists root's dotfiles and tool output
      - kali-home:/home            # persists any non-root user homes
      - ./work:/work               # host <-> container file exchange

    cap_add:
      - NET_ADMIN                  # iface config, iptables, VPNs (NET_RAW is default in Docker)

    # NOTE: kali-rolling ships no sshd, so 2222:22 is dead unless SSH is provisioned.
    # Option A: remove the ports block entirely and use `docker exec -it kali bash`.
    # Option B: provision SSH (better done via a small Dockerfile than a long command):
    #   command: >
    #     bash -c "apt-get update && apt-get install -y openssh-server &&
    #              echo 'root:CHANGE_ME' | chpasswd &&
    #              service ssh start && sleep infinity"
    ports:
      - '2222:22'

    dns:
      - 1.1.1.1
      - 9.9.9.9                    # reliable resolution on locked-down/VPN networks

    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"

    deploy:                        # caps a runaway tool (docker compose v2 honors limits)
      resources:
        limits:
          memory: 4G
          cpus: "2.0"
```

### Validate and start

```sh
cd kali
docker compose config -q     # validate
docker compose up -d         # pull_policy: always refreshes the rolling tag
docker ps --filter name=kali
# kali   kalilinux/kali-rolling   Up
```

On the live host the container is simply `kali` (no project prefix — `container_name`
is pinned).

## Usage

### Get a shell

```sh
# on the Docker host
docker exec -it kali bash

# from anywhere with docker access
ssh miko@192.168.1.50 -t 'sudo docker exec -it kali bash'
```

### Install tooling (persists in kali-root)

```sh
docker exec -it kali bash -c 'apt-get update && apt-get install -y nmap sqlmap hydra'
```

Installs land in the container layer *except* anything under `/root` or `/home` — for
toolsets that matter long-term (metasploit, bloodhound, custom wordlists), keep them
under `/root`. A container recreate keeps `/root` and `/home` but loses apt installs;
re-running the install line is the restore procedure.

### Exchange files with the host

Drop into `<stackdir>/work/` (= `/work` in the container) — captures, wordlists,
exfil. Verified live: the dir exists and is empty.

### Provision SSH (makes 2222 real)

```sh
docker exec -d kali bash -c 'apt-get update && apt-get install -y openssh-server && \
  echo "root:$(openssl rand -hex 16)" | chpasswd && mkdir -p /run/sshd && \
  /usr/sbin/sshd -D'
ssh root@192.168.1.50 -p 2222
```

The password prints nowhere — grab it from `/etc/shadow` handling or just set it
yourself. SSH state does not survive container recreation; re-run after `up -d`.

### Live testing from the box

With `NET_ADMIN` + raw sockets: ARPspoof the gateway, run Responder-style sniffing, pivot
through VPN clients, iptables mangle — all from inside, no host networking games:

```sh
docker exec -it kali bash
# inside:
arpspoof -i eth0 -t 192.168.1.1 192.168.1.50   # example, adapt to target
nmap -sV -p- 192.168.1.0/24
```

## Healthchecks

None — the image ships no healthcheck and the compose adds none; there's no service to
health-check. Liveness is `docker ps` showing `Up`, or:

```sh
docker exec kali true && echo alive
```

The 4G/2.0-CPU caps are the only guardrails; a fork-bombing tool hits the memory cap
and the container gets OOM-killed, restarting cleanly (`restart: unless-stopped`).

## Operations

- **Backup:** nothing server-side matters except loot you care about — pull it out of
  `/work` or `docker cp` it. The volumes are disposable. Runbook:
  [docs/operations.md](docs/operations.md).
- **Upgrades:** `pull_policy: always` + `docker compose up -d` rolls the image; apt
  installs and `/root` state survive, base-image drift doesn't (see
  [docs/troubleshooting.md](docs/troubleshooting.md)).
- **Env/secrets:** none.

## Docs

- [docs/architecture.md](docs/architecture.md) — volumes, capabilities, network position, what's inside the image
- [docs/operations.md](docs/operations.md) — toolset management, SSH provisioning, wiping the box
- [docs/troubleshooting.md](docs/troubleshooting.md) — dead 2222, OOM kills, rolling-tag breakage

## Runbook: a full estate recon pass

Concrete worked sequence using only the verified surface (docker exec + /work):

```sh
# 1. tool install (ephemeral — fine for a one-shot run)
docker exec kali bash -c 'apt-get update -qq && apt-get install -y -qq nmap smbclient hydra'

# 2. full TCP sweep of the lab, service versions, XML out to /work
docker exec kali nmap -sV -p- --open -oX /work/estate.xml 192.168.1.0/24

# 3. SMB enumeration of the NAS (no creds = guest/null session first)
docker exec kali smbclient -L //192.168.1.8 -N -m smb2

# 4. brute the firewall's SSH (OPNsense at .6) with a kept wordlist
docker exec kali hydra -l root -P /root/wordlists/top1000.txt \
  -s 2222 ssh://192.168.1.6:2222 -t 4

# 5. pull results host-side
ls /var/lib/docker/volumes/miko_dockhand_data/_data/stacks/Prod/kali/work/
```

Everything above runs from a single `docker exec` per step; nothing needs to stay
alive between steps, and `/work` is the only durable hand-off point.

## Persistence matrix (what survives what)

| Event | `/root` | `/home` | `/work` | apt installs | running processes |
|---|---|---|---|---|---|
| `docker restart kali` | yes | yes | yes | yes | killed |
| `docker compose up -d` (recreate) | yes | yes | yes | **no** | killed |
| `docker rm kali` + up | yes | yes | yes | no | killed |
| volume rm | **no** | **no** | yes | no | killed |

Rule of thumb: **state you'd miss goes in `/root`; anything else is disposable.**

## docker exec vs provisioned SSH

| | docker exec | SSH :2222 |
|---|---|---|
| Setup | none, always works | provision per container life |
| Remote use | need shell on the host | any LAN machine |
| Long jobs | dies with host ssh session unless `-d` | survives disconnects naturally |
| Port exposure | none | 2222 open on the LAN |

For interactive recon, exec is fine. For multi-hour jobs (full-port sweeps, hydra
runs against the whole /24), provision SSH and run under `tmux`/`nohup` inside.

## Security notes

- The box has `NET_ADMIN` and raw sockets: it can ARPspoof the segment, impersonate
  DHCP, and MITM. That's the point — but it means anything that compromises the
  container owns a position on the LAN.
- 2222, once provisioned, is root-SSH on the LAN with whatever password you set.
  Rotate it per job or key it.
- Loot in `/root` persists indefinitely; wipe with the reset recipe in
  [docs/operations.md](docs/operations.md) when an engagement closes.
- No egress filtering: the box talks to anything. No ingress filtering either beyond
  what Docker publishes (currently nothing live).
