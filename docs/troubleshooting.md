# kali — troubleshooting

Symptom-first. Live: container `kali`, image `kalilinux/kali-rolling`, no healthcheck,
no services — "broken" here means the box won't start, won't resolve, or lost state.

## ssh on 2222 refused

Expected — the rolling image ships **no sshd** (verified). 2222:22 is published but
nothing listens. Fix by provisioning SSH in-container (recipe in
[operations.md](operations.md)), or skip the network entirely:

```sh
docker exec -it kali bash
```

After a container recreate, sshd is gone again unless you baked it into an image.

## "apt-get install vanished after redeploy"

By design. Only `/root`, `/home` (volumes) and `/work` (bind) survive recreates. Keep
a `/root/bootstrap.sh` re-install line and re-run it after `docker compose up -d`.

## Tools fail to resolve names

The container hardcodes `1.1.1.1`/`9.9.9.9` DNS (compose `dns:`). Consequences:

- LAN names (Technitium split-horizon, `.local`, printer names) don't resolve.
  Use IPs or `echo '192.168.1.x name' >> /etc/hosts` per session.
- If outbound 53 to Cloudflare/Quad9 is blocked somewhere upstream, *everything*
  resolution fails. Test: `docker exec kali getent hosts google.com`. Workaround:
  point compose `dns:` at the LAN resolver or `192.168.1.6`.

## Container OOM-killed mid-scan

The 4G memory cap is doing its job. Check:

```sh
docker inspect kali --format '{{.State.OOMKilled}} {{.State.ExitCode}}'
# true 137  => OOM
```

It restarts automatically (`unless-stopped`); `/root` and `/work` are intact. Lower
tool parallelism (hydra `-T`, nmap `--min-rtt`/host batching) or raise the cap in
compose.

## Rolling image pull broke tooling

`pull_policy: always` grabs whatever Kali rolling is that day; Kali rolling is debian
-unstable-based and occasionally ships broken packages. Diagnosis:

```sh
docker images kalilinux/kali-rolling          # old images linger on disk
docker pull kalilinux/kali-rolling            # does the pull itself fail?
```

Pin the last-good digest in compose temporarily (`image: kalilinux/kali-rolling@sha256:...`),
file it against Kali, unpin when rolling recovers.

## Can't reach a target that the host can

The box is on a bridge network — inbound to it only via published ports; outbound is
host-NATed, so targets see `192.168.1.50`. If a target ACLs by source and you need the
host IP exactly, that already works. If you need L2 presence (ARPspoof the segment,
be a rogue DHCP server), the default bridge isn't enough — attach a macvlan to the LAN
phys-interface instead:

```yaml
networks:
  default:
    driver: macvlan
    driver_opts:
      parent: <lan-iface>
      ovs: "false"
```

`NET_ADMIN` is already granted, so the interface work inside the container is fine.

## /work files missing

`./work` is relative to the stack dir. On the live host that's
`/var/lib/docker/volumes/miko_dockhand_data/_data/stacks/Prod/kali/work/` (verified,
currently empty). If you recreated the stack from a different directory, the bind
followed the new stack dir — old files are in the old location.

## Docker itself down after host reboot

Same estate-wide failure as elsewhere: check `systemctl status docker`, kernel/module
mismatch after uncommitted kernel upgrades. `docker start kali` once the daemon is up.

## Troubleshooting appendix: quick decision tree

```
box unusable?
├─ docker ps shows nothing        -> docker daemon down (host reboot/kernel drift):
│                                    systemctl status docker; then docker start kali
├─ Up but exec fails              -> docker logs kali; recreate: docker compose up -d
├─ Up, exec works, no DNS         -> outbound 53 blocked? test:
│                                    docker exec kali getent hosts google.com
│                                    fix: compose dns: -> LAN resolver
├─ tool missing after redeploy    -> by design; /root/bootstrap.sh pattern
├─ scan died mid-run              -> check OOMKilled flag (4G cap); tune parallelism
├─ target unreachable that host can reach -> bridge NAT is fine outbound; for L2
│                                    games attach macvlan
└─ 2222 refused                   -> no sshd in image; provision per operations.md
```

## Forensic hygiene

The box accumulates op state in `/root` forever. Between engagements:

```sh
# nuke everything but the container itself
docker rm -f kali
docker volume rm kali_kali-root kali_kali-home
rm -f /var/lib/docker/volumes/miko_dockhand_data/_data/stacks/Prod/kali/work/*
docker compose -f /var/lib/docker/volumes/miko_dockhand_data/_data/stacks/Prod/kali/compose.yaml up -d
```

Wordlists/tool configs you want kept: export to `/work` first, pull host-side, then
wipe.

## Verified negatives (2026-12-27) — what is NOT wrong

| Check | Result |
|---|---|
| Container running | yes, up for days, `restart: unless-stopped` |
| Image | `kalilinux/kali-rolling`, built 2026-12-20 |
| OS inside | Kali GNU/Linux Rolling (`/etc/os-release`) |
| root uid | 0 (`id` via exec) |
| nmap/sqlmap/hydra/nikto/gobuster | absent (bare base — install per job) |
| metasploit | absent (`/usr/share` zero entries) |
| sshd | absent (2222 dead) |
| /work | present, empty |
| .env / .env.dockhand | effectively empty (1 byte / comment only) |
| memory/cpu caps | 4294967296 B / 2.0 cpus (inspect) |
| log driver | json-file 10m×3 (inspect) |