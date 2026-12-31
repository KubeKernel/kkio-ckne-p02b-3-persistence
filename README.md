# CKNE Prerequisite 02b-3 — iptables Persistence & Counters

Hands-on lab files for the CKNE course.

**Video:** https://youtu.be/4Ot1517Tdj0

Save and restore iptables rules, inspect the restorable rules format, and prove
that rules matched with packet counters.

## What you will do

- Run a disposable netshoot container and recreate a minimal `KUBE-SERVICES` → `KUBE-SVC-DEMO` Service chain.
- Save all tables with `iptables-save > /tmp/rules.v4` and read the file format.
- Restore rules with `iptables-restore < /tmp/rules.v4` and observe that counters are zeroed.
- Generate a new connection attempt to the fake Service endpoint.
- Inspect `pkts` and `bytes` counters with `-v -n`, sorting rules by hits.
- Explain why `nat` counters count new flows, not every packet.

## Contents

- `tasks.md` — the hands-on tasks, reference commands, and verification steps.

## Requirements

- Linux host with Docker and permission to run containers.
- No Kubernetes cluster is required; the lab simulates node rules on a single host.
- The container needs `CAP_NET_ADMIN` for iptables and `CAP_NET_RAW` for raw-socket tools.
- The walkthrough uses `nicolaka/netshoot:latest`, which includes iptables, iproute2, and netcat.

## Run

```bash
docker run --rm -it --cap-add NET_ADMIN --cap-add NET_RAW \
  --name p02-netlab nicolaka/netshoot:latest bash
```

Then follow [`tasks.md`](tasks.md). Use a throwaway container: `iptables-save` and
`iptables-restore` are shown in `/tmp/rules.v4`, which is not kept after cleanup.

The fake Service endpoints are not real servers: the goal is to prove the
save/restore format and that counters match rules, not to receive an application response.

## Companion material

The video, recordings, slides, narration scripts, and rendering configuration
live outside this repository. This prerequisite builds on **CKNE Prerequisite
02a — iptables Fundamentals**, **CKNE Prerequisite 02b-1 — Kubernetes Services
& NodePort**, and **CKNE Prerequisite 02b-2 — Egress NAT & NetworkPolicy**, and
continues with **CKNE Prerequisite 03 — DNS**.

## Trademarks

Linux® is the registered trademark of Linus Torvalds in the U.S. and other countries. Kubernetes® and CKNE are trademarks or registered trademarks of The Linux Foundation. KubeKernel is not affiliated with, sponsored by, or endorsed by The Linux Foundation or the Cloud Native Computing Foundation.
