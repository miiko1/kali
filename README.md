# Kali Linux — Docker Compose Lab

A persistent, containerized [Kali Linux rolling](https://hub.docker.com/r/kalilinux/kali-rolling) environment for pentesting and security tooling, managed with Docker Compose.

## Prerequisites

- Docker Engine 20.10+ with the Compose v2 plugin (`docker compose version` should work)
- ~2 GB free disk space for the image, more as you install tools

## Quick Start

```bash
# 1. Save the compose file (from kali-compose-improved.yml) as compose.yml
# 2. Create the host exchange directory
mkdir -p work

# 3. Pull the latest image and start the container
docker compose up -d

# 4. Get a shell inside the container
docker exec -it kali bash
```

Stop and start the lab:

```bash
docker compose stop        # stop, keep everything
docker compose start       # start again
docker compose down        # remove the container (volumes and ./work survive)
```

## What's in the Compose File

| Setting | Purpose |
| --- | --- |
| `image: kalilinux/kali-rolling` | Official rolling-release Kali image (minimal — install tools as needed) |
| `stdin_open: true` + `tty: true` | Keeps the container's bash alive in the background (`docker run -it` equivalent) |
| `kali-root:/root` | Persists root's dotfiles, tool configs, and scan output |
| `kali-home:/home` | Persists any non-root user homes you create |
| `./work:/work` | Shared folder between host and container — drop files in `./work` on the host, find them at `/work` inside |
| `cap_add: NET_ADMIN` | Allows interface configuration, iptables, and VPN setup inside the container (raw sockets used by `nmap -sS` etc. are already permitted by Docker's default capabilities) |
| `pull_policy: always` | Refreshes the rolling image on every `docker compose up` |
| `dns: 1.1.1.1 / 9.9.9.9` | Reliable name resolution on locked-down or VPN networks |
| `deploy.resources.limits` | Caps the container at 4 GB RAM / 2 CPUs so runaway tools can't starve the host |
| `logging` | Rotates container logs (10 MB × 3 files) |

## First Things to Do Inside the Container

The rolling image is minimal. Update and install what you need:

```bash
apt update && apt full-upgrade -y

# Common starting points — pick one:
apt install -y kali-linux-headless   # the standard CLI toolset (large)
apt install -y kali-tools-top10      # just the top 10 tools
apt install -y nmap metasploit-framework gobuster   # ...or install individually
```

> **Note:** tools installed with `apt` live in the container's writable layer. They survive `docker compose stop/start`, but are lost if the container is recreated (`down` + `up` after an image update). Your files under `/root`, `/home`, and `/work` always survive. For a fully reproducible toolset, bake the packages into a small `Dockerfile` instead.

## Getting Files In and Out

Use the shared folder — no `docker cp` needed:

```javascript
host:   ./work/scan-results.xml
kali:   /work/scan-results.xml
```

## SSH Access (Optional)

The published port `2222:22` only works if an SSH server is installed and running — the stock image has neither. Two options:

**Option A — skip SSH (recommended).** Remove the `ports:` block and just use `docker exec -it kali bash`.

**Option B — enable SSH.** Quickest throwaway way:

```bash
docker exec -it kali bash -c \
  "apt update && apt install -y openssh-server && \
   echo 'root:CHANGE_ME' | chpasswd && service ssh start"
ssh -p 2222 root@localhost
```

For anything beyond a throwaway lab, build a proper image instead — create a `Dockerfile` next to your compose file:

```dockerfile
FROM kalilinux/kali-rolling
RUN apt-get update && apt-get install -y openssh-server kali-linux-headless \
 && echo 'root:CHANGE_ME' | chpasswd \
 && mkdir -p /run/sshd
CMD ["/usr/sbin/sshd", "-D"]
```

Then replace `image: kalilinux/kali-rolling` with `build: .` in the compose file (and drop `stdin_open`/`tty`, since `sshd -D` keeps the container alive on its own).

## Updating Kali

```bash
docker compose pull     # fetch the latest rolling image
docker compose up -d    # recreate the container (apt-installed tools are lost; volumes are not)
```

For a reproducible environment, pin a dated tag instead of `rolling`, e.g. `kalilinux/kali-last-release`.

## Troubleshooting

| Symptom | Fix |
| --- | --- |
| Container exits immediately / restart-loops | Make sure `stdin_open: true` and `tty: true` are present (or that a long-running command like `sshd -D` is the entrypoint) |
| `ssh -p 2222` connection refused | sshd isn't installed/running — see *SSH Access* above |
| Scans fail to resolve hostnames | The `dns:` block is being overridden; check for VPN/corporate resolver interference |
| `docker compose down` wiped my tools | Expected — only volumes persist. Bake tools into a `Dockerfile` |
| Permission errors configuring interfaces | Ensure `cap_add: NET_ADMIN` is present |