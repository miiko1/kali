# Kali Linux Docker Compose lab

A minimal, persistent [Kali Linux rolling](https://hub.docker.com/r/kalilinux/kali-rolling) environment for authorized security testing and tool evaluation. Docker Compose manages the container, persistent storage, host file exchange, and resource limits.

The base image provides a command-line environment, not a desktop or a complete penetration-testing toolset. Install only the tools you need.

> **Security and authorization:** Use this lab only on systems and networks you own or have explicit permission to test. The container has the `NET_ADMIN` capability and shares `./work` with the host. It is not a substitute for a hardened virtual machine or an isolated engagement environment.

## Contents

- [Features](#features)
- [Stack](#stack)
- [Architecture](#architecture)
- [Requirements](#requirements)
- [Installation](#installation)
- [Quick start](#quick-start)
- [Usage](#usage)
- [Configuration](#configuration)
- [Persistence and reproducibility](#persistence-and-reproducibility)
- [SSH access](#ssh-access)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)
- [Support](#support)
- [References](#references)
- [License](#license)

## Features

- Uses the official `kalilinux/kali-rolling` image.
- Persists `/root` and `/home` in named Docker volumes.
- Exchanges files with the host through `./work`, mounted at `/work`.
- Supports network administration and VPN configuration through `NET_ADMIN`.
- Limits the container to 4 GB of memory and 2 CPUs.
- Rotates container logs and refreshes the rolling image on `docker compose up`.

## Stack

| Service | Image | Notes |
| --- | --- | --- |
| `kali` | `kalilinux/kali-rolling` | `pull_policy: always` (rolling tag moves fast); `stdin_open`/`tty` so `docker compose exec` and a bare `sleep infinity`-style life work; no healthcheck (nothing to probe in a minimal CLI image). |

The compose file defines no environment interpolation, so there is no `.env` — every setting is
edited directly in `compose.yaml` (see [Configuration](#configuration)).

## Architecture

```
host
 ├── ./work  ──────────────►  /work        (bind, read-write: file exchange)
 ├── volume kali-root  ────►  /root        (named: dotfiles + tool output)
 ├── volume kali-home  ────►  /home        (named: non-root user homes)
 └── port 2222 ────────────►  22/tcp       (published; dead until sshd is provisioned)

container: NET_ADMIN, dns 1.1.1.1 + 9.9.9.9, limits 4G/2 CPUs,
           logs json-file 10m x3
```

No reverse proxy or public URL is involved — this is a CLI toolbox, reached with
`docker compose exec kali bash`. On the homelab estate it runs as a Dockhand git stack on the
Docker host (192.168.1.50), container name `kali`, port `2222` published on all interfaces.

## Requirements

- Git.
- Docker Engine with the Docker Compose v2 plugin.
- Permission to run Docker commands on the host.
- Enough disk space for the base image, installed packages, and scan output. Large toolsets such as `kali-linux-headless` require several additional gigabytes.

Verify the Docker installation before continuing:

```bash
docker --version
docker compose version
```

Both commands should print version information and exit successfully.

## Installation

1. Clone the repository and enter its directory:

   ```bash
   git clone https://gitea.miikonet.net/miikonet/kali.git
   cd kali
   ```

2. Review `compose.yaml`. Change the time zone, published SSH port, DNS servers, or resource limits if they do not fit your environment. See [Configuration](#configuration).

3. Create the host directory used for file exchange:

   ```bash
   mkdir -p work
   ```

### compose.yaml

The complete stack (committed as `compose.yaml`):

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

## Quick start

Start the lab in the background:

```bash
docker compose up -d
```

The `pull_policy: always` setting makes Compose check for a newer rolling image before starting the container.

Verify that the service is running and that it contains Kali Linux:

```bash
docker compose ps
docker compose exec kali cat /etc/os-release
```

The `kali` service should have a `running` status, and the operating-system information should include:

```text
ID=kali
```

Open an interactive shell:

```bash
docker compose exec kali bash
```

You should receive a root shell with the hostname `kali`. Type `exit` to leave the shell without stopping the container.

## Usage

### Install security tools

The rolling image is intentionally minimal. From the container shell, update the operating system and install one toolset or selected packages:

```bash
apt update
apt full-upgrade -y

# Small starter set:
apt install -y kali-tools-top10

# Or install the standard command-line toolset (large):
# apt install -y kali-linux-headless

# Or install only selected tools:
# apt install -y nmap metasploit-framework gobuster
```

Installed packages remain available after `stop` and `start`, but not after Compose replaces the container. See [Persistence and reproducibility](#persistence-and-reproducibility).

### Exchange files with the host

Files in `work` on the host appear at `/work` in the container. For example:

```text
Host:      ./work/scan-results.xml
Container: /work/scan-results.xml
```

Use this directory instead of `docker cp` for routine file transfers. Check host filesystem permissions if the container cannot read or write a file.

### Manage the container

Run these commands from the repository directory:

| Command | Result |
| --- | --- |
| `docker compose ps` | Shows the service and container status. |
| `docker compose logs --tail=100 kali` | Shows the most recent container logs. |
| `docker compose stop` | Stops the container without removing it. |
| `docker compose start` | Starts the existing container again. |
| `docker compose restart kali` | Restarts the container. |
| `docker compose down` | Removes the container and network; named volumes and `./work` remain. |

The `restart: unless-stopped` policy restarts the container after a Docker daemon or host restart unless you explicitly stopped it.

> **Data loss warning:** Do not run `docker compose down --volumes` unless you intend to delete the named volumes and their contents. Back up important data separately; Docker volumes are not backups.

### Update Kali

To fetch the latest rolling image and recreate the container when the image changes:

```bash
docker compose pull
docker compose up -d
```

Your files in `/root`, `/home`, and `/work` remain, but packages installed only in the old container are lost. Reinstall them or use a custom image as described below.

To update packages without replacing the container, run `apt update && apt full-upgrade -y` inside the container instead.

## Configuration

Edit `compose.yaml` before running `docker compose up -d`. Validate the resulting file with `docker compose config --quiet`.

| Setting | Default | Purpose |
| --- | --- | --- |
| `image` | `kalilinux/kali-rolling` | Uses Kali's official rolling-release image. |
| `environment.TZ` | `Australia/Perth` | Sets the container time zone. |
| `ports` | `2222:22` | Publishes container SSH on host port 2222; SSH is not installed by default. |
| `dns` | `1.1.1.1`, `9.9.9.9` | Uses Cloudflare and Quad9 resolvers. Change these if your network requires internal or VPN DNS servers. |
| `cap_add` | `NET_ADMIN` | Permits interface configuration, firewall changes, and VPN setup. Docker's default capabilities already include `NET_RAW`. |
| `deploy.resources.limits` | 4 GB memory, 2 CPUs | Limits container resource consumption when using Docker Compose v2. |
| `logging` | 10 MB, 3 files | Limits local JSON log growth. |
| `pull_policy` | `always` | Checks for a new rolling image on every `docker compose up`. |

Publishing `2222:22` without a host address can expose SSH on all host interfaces. Remove the `ports` block if you do not need SSH, or bind it to localhost as shown in [SSH access](#ssh-access).

## Persistence and reproducibility

| Data | Storage location | Survives container replacement? |
| --- | --- | --- |
| Root user's files and configuration | `kali-root` named volume, mounted at `/root` | Yes |
| Non-root user home directories | `kali-home` named volume, mounted at `/home` | Yes |
| Host exchange files | `./work`, mounted at `/work` | Yes |
| Packages installed with `apt` | Container writable layer | No |
| Other files outside mounted paths | Container writable layer | No |

For a reproducible toolset, create a `Dockerfile` based on `kalilinux/kali-rolling`, install the required packages there, and replace `image:` with `build: .` in `compose.yaml`. Pin the base image by digest when the exact image version matters; both `kali-rolling` and other release tags can move over time.

Keep Dockerfile and Compose changes in version control, and store important scan results in `./work` or another backed-up location.

## SSH access

The stock Kali image does not include or start an SSH server, so the published port does not provide SSH access by default. For local administration, prefer:

```bash
docker compose exec kali bash
```

If you need SSH, provision `openssh-server` in a custom image rather than configuring a long-running container interactively. Use a non-root account and key-based authentication, disable password and root login, and restrict the published port to localhost when remote access is unnecessary:

```yaml
ports:
  - "127.0.0.1:2222:22"
```

After starting and verifying the SSH server, connect with:

```bash
ssh -p 2222 <username>@localhost
```

Replace `<username>` with the non-root account you created; do not include the angle brackets.

## Troubleshooting

| Symptom | Likely cause and recovery |
| --- | --- |
| Cannot connect to the Docker daemon | Start Docker and confirm that your user has permission to access it. Run `docker info` for details. |
| Container exits or repeatedly restarts | Inspect `docker compose logs kali`. The base configuration uses `stdin_open: true` and `tty: true`; a custom image must run a foreground process if these are removed. |
| `docker compose exec` reports that the service is not running | Run `docker compose ps`, then start the service with `docker compose up -d`. |
| SSH on port 2222 refuses connections | The base image has no running SSH server. Use `docker compose exec kali bash` or follow [SSH access](#ssh-access). |
| Host port 2222 is already allocated | Change the host side of the mapping, for example to `"2223:22"`, and connect with `ssh -p 2223`. |
| Hostnames do not resolve | Check VPN or corporate DNS requirements and replace the public resolvers in `compose.yaml` if necessary. |
| Tools disappear after an update | Container replacement removes the writable layer. Reinstall the packages or build them into a custom image. |
| Files in `/work` cannot be read or written | Check the ownership and permissions of `./work` on the host and the user running inside the container. |

For a configuration error, run `docker compose config` to inspect the fully resolved Compose model before recreating the service.

## Contributing

Propose changes through an issue or pull request. Keep documentation and behavior synchronized: when you change `compose.yaml`, update the relevant commands, defaults, and persistence notes in this README.

Before submitting a change:

1. Validate Compose with `docker compose config --quiet`.
2. Test the quick start and any commands you changed.
3. Preview Markdown formatting, anchors, and links on Gitea.
4. Keep the change focused and remove secrets or environment-specific data from examples.

## Support

Use the [repository issue tracker](https://gitea.miikonet.net/miikonet/kali/issues) to report documentation errors, request improvements, or ask project-specific questions. Include the command, relevant error output, and your Docker and Compose versions. Remove credentials, tokens, private addresses, and sensitive scan results before posting.

For upstream behavior and technical background, see [References](#references).

## References

- [Kali Linux: Using Kali Docker Images](https://www.kali.org/docs/containers/using-kali-docker-images/) — Official guidance for running and updating Kali containers.
- [Kali Linux rolling image on Docker Hub](https://hub.docker.com/r/kalilinux/kali-rolling) — Image source, tags, and usage information.
- [Docker Compose documentation](https://docs.docker.com/compose/) — Guidance for Compose installation, commands, and container lifecycle management.
- [Docker Compose file reference](https://docs.docker.com/reference/compose-file/) — Reference for the service, volume, networking, capability, logging, and resource settings used in `compose.yaml`.
- [Docker Engine security](https://docs.docker.com/engine/security/) — Docker daemon and container security considerations.
- [Documentation best practices for GitHub and Gitea](https://gitea.miikonet.net/miikonet/Documentation-best-practices-for-GitHub-and-Gitea/src/branch/main) — Structure, clarity, accessibility, and validation guidance used for this README.

## License

This project is distributed under the MIT License. See [LICENSE](LICENSE) for the full license text.
