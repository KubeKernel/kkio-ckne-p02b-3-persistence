# Foundational Concepts and Tools Prerequisite 02b-3 – iptables Persistence & Counters

Builds on Prerequisite 02a – iptables fundamentals, Prerequisite 02b-1 – Kubernetes Services & NodePort, and Prerequisite 02b-2 – Egress NAT & NetworkPolicy.
The fake demo endpoints are not a working application.

**Covers prereqs for:** preserving node rules across reboot and proving rule matches with counters for lab01-cni, lab03-traffic, and lab04-security troubleshooting

This episode covers `iptables-save`, `iptables-restore`, the saved rules file format, and verifying rule matches with packet counters.

---

## Setup

```bash
# Run as root or with CAP_NET_ADMIN — use docker-in-docker or a real VM
docker run --rm -it --cap-add NET_ADMIN --cap-add NET_RAW \
  --name p02-netlab nicolaka/netshoot:latest bash
# netshoot is a disposable Linux networking toolbox image with iptables, iproute2,
# netcat, tcpdump and ping; here it stands in for a Kubernetes node network namespace.
# `nc -zv 10.96.0.10 80` tests the fake Service port: -z is zero-I/O mode (connect
# only, no data) and -v is verbose; no endpoint answers, but the first SYN bumps counters.
# The video runs the same image detached with `sleep infinity` and prefixes each command
# with `docker exec p02-netlab`.
```

---

## Task 1 – Saving and Restoring Rules

```bash
# This fresh container has no P02b-1 Service chains; recreate a minimal demo first:
iptables -t nat -N KUBE-SERVICES
iptables -t nat -N KUBE-SVC-DEMO
iptables -t nat -A KUBE-SERVICES -d 10.96.0.10/32 -p tcp --dport 80 -j KUBE-SVC-DEMO
iptables -t nat -A KUBE-SVC-DEMO -p tcp -j DNAT --to-destination 10.244.1.5:8080
iptables -t nat -A OUTPUT -j KUBE-SERVICES

# Export all rules
iptables-save > /tmp/rules.v4
cat /tmp/rules.v4
# Read the dump: *nat starts a table; :CHAIN POLICY [pkts:bytes] declares chains;
# -A lines are rules; COMMIT ends the table.

# Restore (e.g., after reboot; zeroes counters)
iptables-restore < /tmp/rules.v4
# -z = zero-I/O connect test (no data), -v = verbose.
timeout 2 nc -zv 10.96.0.10 80 || true

# Count hits on a rule (-v verbose shows packet/byte counters; column 1 is pkts)
iptables -t nat -L KUBE-SERVICES -v -n | sort -k1 -rn | head -5
# In nat, high pkts = many new connections matched since reset (later packets use conntrack).
# Chain/header lines may also sort into the top five.
```

---

## Summary: persistence and proof

| Command / concept | What it proves or preserves |
|-------------------|-----------------------------|
| `iptables-save > /tmp/rules.v4` | Dumps all tables in restorable text; on a real node the file persists across reboot |
| `*nat`, `:CHAIN`, `-A`, `COMMIT` | Structure of the saved rules file |
| `iptables-restore < /tmp/rules.v4` | Restores saved rules and zeroes packet counters |
| `iptables -t nat -L KUBE-SERVICES -v -n` | Shows `pkts` and `bytes` counters proving matches |
| `sort -k1 -rn \| head -5` | Puts the busiest rules first; column 1 is `pkts` |

---

## Next

Continue with Prerequisite 03 – DNS.

## Related CKNE labs

Use this model in Lab 01, Lab 03, and Lab 04.

<!-- advanced:start -->
## Related advanced videos

- Advanced 02: connect() and the TCP three-way handshake, SYN retransmit with doubling delay
- Advanced 13: Socket hash tables (inet_hashtables)
- Advanced 14: The conntrack hash table
- Advanced 23: Probabilistic load balancing in iptables (--probability, kube-proxy chains)
<!-- advanced:end -->
