# kali — operations

Live container: `kali` (name pinned), image `kalilinux/kali-rolling`, on the Docker host
(canonical `192.168.1.21`, scrub `192.168.1.50`). Stack dir:
`/var/lib/docker/volumes/miko_dockhand_data/_data/stacks/Prod/kali/` — Dockhand git
stack; edits go through this repo.

## Everyday commands

```sh
# it should just be Up, idle
docker ps --filter name=kali

# shell
docker exec -it kali bash

# stop when done with a job (volumes persist)
docker stop kali
```

## Toolset management

Installs are ephemeral (container layer). Two-tier approach:

**Session tools** — install, use, lose:

```sh
docker exec -it kali bash -c 'apt-get update && apt-get install -y nmap hydra'
```

**Keepers** — anything under `/root` persists across recreates:

```sh
docker exec -it kali bash
mkdir -p /root/tools /root/wordlists
git clone https://github.com/ropnop/... /root/tools/x   # examples
# big installs: keep the .deb cache or install script under /root so a
# recreate only costs a re-run, not a re-download:
apt-get install -y download-dir=/root/tools/debs ...
```

A practical keeper is a one-line bootstrap script:

```sh
# /root/bootstrap.sh — survives recreates; run after any docker compose up -d
apt-get update -qq && apt-get install -y -qq nmap sqlmap hydra nikto git curl
```

## SSH access (provisioning the dead 2222)

The image has no sshd. Provision in-container (survives until recreate):

```sh
docker exec -d kali bash -c '
  apt-get update -qq && apt-get install -y -qq openssh-server &&
  echo "root:YOURPASS" | chpasswd &&
  mkdir -p /run/sshd &&
  /usr/sbin/sshd -D -o PermitRootLogin=yes'
ssh root@192.168.1.50 -p 2222
```

Make it durable by adding the same lines to `/root/.bashrc`'s startup or converting the
stack to a tiny Dockerfile (`FROM kalilinux/kali-rolling` + sshd + bootstrap) — then
SSH exists on every recreate.

## File exchange

`<stackdir>/work/` ↔ `/work/`. From the host:

```sh
ls /var/lib/docker/volumes/miko_dockhand_data/_data/stacks/Prod/kali/work/
```

Pull captures out before recreating anything drastic — `/work` is host-side, but
anything you left in `/root` or `/tmp` is container-layer or volume-bound.

## Wipe / reset the box

Full reset to a fresh Kali with zero traces of past ops:

```sh
docker rm -f kali
docker volume rm kali_kali-root kali_kali-home
rm -rf /var/lib/docker/volumes/miko_dockhand_data/_data/stacks/Prod/kali/work/*
docker compose -f <stackdir>/compose.yaml up -d
```

Selective wipe: `docker exec kali bash -c 'rm -rf /root/* /tmp/*'` keeps apt state.

## Upgrade / roll the image

`pull_policy: always` means every `docker compose up -d` pulls the current rolling
tag. Kali rolling moves fast; if a pull breaks tooling:

```sh
# find the previous image still on disk
docker images kalilinux/kali-rolling
# pin it temporarily in compose (image: kalilinux/kali-rolling@sha256:<old>)
```

See [troubleshooting.md](troubleshooting.md) for the rolling-tag failure patterns.

## Backup

Nothing to back up except loot:

```sh
docker cp kali:/root/loot.tar.gz ./loot-$(date +%F).tar.gz
```

Wordlists and tool configs under `/root` ride along if you tar the volume:

```sh
docker run --rm -v kali_kali-root:/data -v $PWD:/out alpine \
  tar czf /out/kali-root-$(date +%F).tar.gz -C /data .
```

## Dockhand specifics

- Git stack — push to `gitea.miikonet.net/miikonet/kali`, redeploy from Dockhand.
- `.env.dockhand` is auto-generated, empty (comment header). No variables exist.
- Recreates via Dockhand keep `kali_kali-root`/`kali_kali-home` (named volumes) and
  `./work` (stack-dir bind) — your persistent state is exactly those three.
