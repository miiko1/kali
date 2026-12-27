# kali — API

Kali here is not a service — there is no HTTP API, no published daemon, nothing to
curl. The "API" is the access surface: `docker exec`, the (dead-until-provisioned)
SSH port, and the `/work` exchange directory. This page documents all three
precisely, with verified behavior.

## Surface 1: docker exec (primary, always works)

```sh
# interactive root shell on the Docker host (192.168.1.21)
docker exec -it kali bash

# one-shot commands
docker exec kali nmap -sV 192.168.1.0/24 -oN /work/estate.nmap
docker exec -d kali bash -c 'hydra -l admin -P /work/wordlists.txt 192.168.1.6 ssh://...'
```

Verified live properties that shape usage:

- Runs as **root** (`id` → uid=0), so anything in-container is unrestricted.
- `tty: true` + `stdin_open: true` in compose — `exec -it` is the intended UX.
- **No tooling preinstalled** (verified: no nmap/sqlmap/hydra/nikto/gobuster, no
  metasploit). Install per session: `apt-get update && apt-get install -y <tool>`.
  Installs die on container recreate; keep keepers under `/root` (volume).
- DNS is `1.1.1.1`/`9.9.9.9` — LAN names (Technitium horizons, `.local`) don't
  resolve from inside. Use IPs or patch `/etc/hosts` per session.
- Resource ceiling: 4 GB RAM / 2.0 CPU (verified via inspect: 4294967296 /
  2000000000). Heavy jobs OOM-kill and the container auto-restarts.

## Surface 2: SSH on 2222 (dead by default)

The rolling image ships **no sshd** — `2222:22` is published to nothing (verified:
port closed, no sshd binary). Provision it in-container:

```sh
docker exec -d kali bash -c '
  apt-get update -qq && apt-get install -y -qq openssh-server &&
  echo "root:$(openssl rand -hex 16)" | chpasswd &&
  mkdir -p /run/sshd && /usr/sbin/sshd -D -o PermitRootLogin=yes'

ssh root@192.168.1.21 -p 2222
```

- Password is random per provision; grab it from `/etc/shadow` handling or set your
  own string.
- State vanishes on container recreate — re-run, or bake sshd into a small Dockerfile.
- From the LAN this is the only remote shell that isn't "you're already on the host".

## Surface 3: /work exchange directory

Bind mount `<stackdir>/work` ↔ `/work`. Verified live: exists, empty.

Protocol:

- **Into the box:** drop files on the host at
  `/var/lib/docker/volumes/miko_dockhand_data/_data/stacks/Prod/kali/work/` — visible
  instantly inside, no restart.
- **Out of the box:** write to `/work/`; it lands host-side with container-root
  ownership (chown on the host if that matters).
- Use cases: wordlists in, captures/loot out, nmap XML in/out.
- `/work` survives container recreation (it's a host dir); `/tmp` and the container
  layer don't.

## Machine-readable output conventions

No API means no JSON endpoints; the conventions are tool-native:

```sh
# nmap -> parseable XML out to /work
docker exec kali sh -c 'apt-get install -y -qq nmap && nmap -oX /work/estate.xml 192.168.1.0/24'

# pull to the host and parse
xmllint --format /path/stacks/Prod/kali/work/estate.xml | grep hostname
```

Anything you want API-shaped (a REST wrapper around a recon run, a cron-driven
scanner) belongs as a script under `/root` in the box plus a host-side cron hitting
`docker exec` — not as a service in this stack.

## What would make it a real service

If this ever grows a persistent attack surface, the pattern used by the rest of the
estate applies: add a compose service (e.g. a resident BloodHound/PyLanceDD
renderer, a Cobalt Strike teamserver), give it a Caddy vhost, and document it here.
Today: exec-only by design.