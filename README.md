# Lab: Inspecting Listening TCP and UDP Sockets with `ss`

- **Series:** linux-ops-mastery — RHCSA Networking
- **Subjects covered:** Socket inventory, `ss` from `iproute2`, `-t` TCP, `-u` UDP, `-n` numeric ports, `-a` all states, `-l` listening only, `-p` process mapping (root), IPv4 filtering (`-4`), correlating **LISTEN** rows with services, replacing deprecated `netstat`
- **Career arcs covered:** RHCSA (service troubleshooting on EX200), RHCE (post-deploy verification playbooks), SRE ("who holds port 443?"), DevOps (Compose port clashes), AI/MLOps (TensorBoard / Jupyter port hygiene on shared GPU servers)
- **Prerequisite:** Basic systemd unit awareness (`systemctl status`) — helpful but not mandatory
- **Time Estimate:** 35 to 50 minutes
- **Difficulty arc:** Task 1 foundation · 2–3 core `ss` filters · 4–5 map sockets to PIDs · 6 exam-realistic capstone

---

## Objective

Move from "something is listening" to **exactly which addresses, ports, protocols, and processes** own the sockets on a RHEL 9 host. By the end of this lab you can use `ss` to enumerate listeners, distinguish **TCP** vs **UDP**, read **queue depths**, and (as root) attach **process names** to ports — the same skill you use when `httpd` fails to bind or a container collides with the host.

The capstone is the RHCSA-realistic prompt: *"Show all listening TCP and UDP IPv4 sockets numerically; identify which process listens on TCP port 22; save the filtered listener list to `/root/listeners.txt`."*

> **Lab safety note:** `ss -p` and aggressive UDP scanning can be **noisy** on shared networks. Stay on lab VMs. Do not point diagnostic floods at production hosts.

---

## Concept: Sockets Are the Kernel's Doorbells for the Network Stack

A **socket** pairs `(protocol, local address, local port[, remote …], state)` in the kernel. **LISTEN** means the application asked the kernel to accept inbound connections on that tuple. `ss` reads `/proc/net/tcp`, `/proc/net/udp`, and netlink — faster and more accurate than parsing `netstat` tables on busy servers.

```
   ┌───────────────┐      bind(listen)       ┌───────────────┐
   │  sshd         │ ─────────────────────► │  TCP :22      │
   │  (userspace)  │                        │  LISTEN       │
   └───────────────┘                        └───────────────┘
         ▲                                         │
         │                                         │
         └──────────── `ss -ltnp` maps PID ◄───────┘
```

> **Why this matters:** When a service "will not start," the first question is **port conflict**. `ss` answers it in one second — faster than reading journald guessing.

---

## 📜 Why Socket Inspection Tools Exist — The Story

Early BSD UNIX shipped `netstat` as the universal network statistics tool — routing table, interfaces, and sockets in one binary. As Linux scaled to **tens of thousands** of connections per host, `/proc` parsing became a bottleneck and the information model splintered across many files.

The `iproute2` project introduced **`ss` (socket statistics)** to query the kernel through **netlink** and tightly formatted `/proc` snapshots — giving administrators O(1) feels on common queries even when connection counts exploded. Red Hat documentation now steers administrators toward `ip`, `ss`, and `nmcli` rather than legacy `ifconfig`/`netstat` patterns.

UDP, being connectionless, never shows `ESTAB` the same way TCP does — yet **listening** and **active** UDP sockets still appear in inventory lists. Firewalls and service meshes added more indirection, but the kernel's socket table remains the **ground truth** for "is anything bound here?"

> **The point of the story:** `ss` is not trivia — it is how you debug **bind: address already in use** without rebooting randomly.

---

## 👪 The `ss` Option Family — Who Lives There

### Transport and socket class filters

| Flag | Includes |
|---|---|
| `-t` | TCP sockets |
| `-u` | UDP sockets |
| `-x` | UNIX domain sockets (local IPC) |
| `-w` | RAW sockets (rare; security-sensitive) |

### Presentation flags you will memorize

| Flag | Effect |
|---|---|
| `-n` | Numeric ports (skip slow DNS lookups) |
| `-a` | All socket states (not only connected) |
| `-l` | Listening sockets |
| `-p` | Show process using socket (often needs root) |
| `-4` / `-6` | IPv4-only / IPv6-only |

### Common composite recipes

| Recipe | Use case |
|---|---|
| `ss -tlnp` | Classic "what TCP ports are open?" |
| `ss -ulnp` | UDP listeners with PID |
| `ss -tuna4` | All TCP+UDP, numeric, all states, IPv4 |

> **The point of the family tree:** Build recipes from **transport + state + numeric + address family**. Everything else is decoration.

---

## 🔬 The Anatomy of `ss -tlnp` Output — In One Diagram

```
$ ss -tlnp
State  Recv-Q Send-Q Local Address:Port Peer Address:Port Process
LISTEN 0      128    0.0.0.0:22        0.0.0.0:*     users:(("sshd",pid=812,fd=3))
 │      │      │         │   │            │  │              │
 │      │      │         │   │            │  │              └─ Binary name + pid + fd
 │      │      │         │   │            │  └─ Wildcard remote (listening socket)
 │      │      │         │   └─ Port 22 (SSH)
 │      │      │         └─ Local bind address (all IPv4 interfaces)
 │      │      └─ Send-Q: backlog / buffer hints (interpretation varies by proto)
 │      └─ Recv-Q: queued bytes / incomplete connections for LISTEN (depends on state)
 └─ Socket state — LISTEN means accept() is active
```

> **Reading rule:** For troubleshooting binds, **Local Address:Port** and **Process** columns matter most.

---

## 📚 `ss` Listener Reference Table

| Task | Command | Notes |
|---|---|---|
| All TCP listeners (numeric) | `ss -tln` | Fast, no PID |
| TCP listeners + PID | `sudo ss -tlnp` | Needs root for all processes |
| All TCP+UDP, IPv4, numeric | `ss -tuna4` | Matches RHCSA-style breadth |
| Filter port 22 | `ss -tlnp sport = :22` | Modern `ss` socket filter syntax |
| Show timers | `ss -o` | TCP timer debugging (RHCE-ish) |
| Compare with unit | `systemctl status sshd` | Confirms expected service |

> **Rule one of socket labs:** Always add **`-n`** in scripts — reverse DNS lookups make `ss` feel "hung."

---

## 🎯 Career Pathway Sidebar

| Level | Why this lab matters |
|---|---|
| **RHCSA candidate** | You must prove a service is listening on the requested port after configuration changes. |
| **RHCE candidate** | Handler tasks often end with `ss` or `wait_for` port checks before marking a play successful. |
| **SRE / Platform** | Incident command: `ss -lntp | grep ':443'` — who stole the VIP? |
| **DevOps** | CI smoke tests: assert `ss -tln | grep ':8080'` after container publish. |
| **AI / MLOps** | Shared GPU nodes: find stray **Jupyter** `LISTEN` on `0.0.0.0` before exfiltration risk reviews. |

---

## 🔧 The 6 Tasks

> Six phases that build **listener inventory** and **PID correlation**.

---

### Task 1 — Baseline socket count and replace `netstat` muscle memory

**Purpose:** Run broad `ss` summaries and notice how many sockets a quiet RHEL host still maintains.

```bash
ss -s
ss -ant | head -n 15
```

**Human-Readable Breakdown:** `ss -s` prints totals by transport/state; `ss -ant` shows first TCP sockets in all states (syn-sent through closed-wait) — truncated for readability.

**Reading it left to right:** `-a` includes listening and non-listening; `-n` is omitted here to show default behavior (may attempt DNS — observe delay).

**The story:** Seeing **thousands** of `TIME-WAIT` rows is normal on busy web nodes — do not panic until you compare to baseline.

**Expected output:**

```text
Total: 180
TCP:   12 (estab 3, closed 0, orphaned 0, timewait 2, listen 5)
...
State      Recv-Q Send-Q Local Address:Port Peer Address:Port
LISTEN     0      128    0.0.0.0:22         0.0.0.0:*
ESTAB      0      0      192.168.122.45:22  192.168.122.1:52311
...
```

**Switches**

| Token | Meaning |
|---|---|
| `-s` | Summary statistics |
| `-ant` | All TCP sockets, numeric ports off, with timers column variant |
| `head` | Truncate huge outputs in class |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| Slow `ss` | Add `-n` to skip DNS |
| Huge output | Add filters (`state listening`, `sport = :PORT`) |

---

### Task 2 — Core pattern: all TCP and UDP IPv4 sockets numerically (`ss -tuna4`)

**Purpose:** Execute the lab's headline command and read TCP vs UDP rows side by side.

```bash
ss -tuna4 | head -n 25
```

**Human-Readable Breakdown:** Show TCP and UDP sockets, all states, numeric, IPv4-only, first 25 lines.

**Reading it left to right:** `-t` and `-u` combine; `-a` ensures listening rows appear; `-n` avoids PTR lookups; `-4` drops IPv6 duplicates for clarity.

**The story:** This is the **kitchen-sink** view you screenshot when auditors ask "what is exposed?"

**Expected output:**

```text
Netid State  Recv-Q Send-Q Local Address:Port  Peer Address:Port Process
udp   UNCONN 0      0      127.0.0.1:323       0.0.0.0:*
udp   UNCONN 0      0      0.0.0.0:68          0.0.0.0:*
tcp   LISTEN 0      128    0.0.0.0:22          0.0.0.0:*
tcp   LISTEN 0      128    127.0.0.1:631       0.0.0.0:*
tcp   ESTAB  0      0      192.168.122.45:22   192.168.122.1:52311
...
```

**Switches**

| Token | Meaning |
|---|---|
| `-tuna4` | TCP + UDP, all states, numeric, IPv4 |
| `UNCONN` | Typical UDP state name in `ss` output |
| `LISTEN` | TCP accept backlog active |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| No UDP rows | Kernel has no UDP sockets right now — start `chronyd` or DHCP client |
| IPv6 only services | Drop `-4` or add parallel `-6` command |

---

### Task 3 — Listening-only views: split TCP and UDP listener tables

**Purpose:** Reduce noise by filtering to **LISTEN** / **UNCONN** server sockets.

```bash
ss -tln4
ss -uln4
```

**Human-Readable Breakdown:** TCP listeners on IPv4, then UDP "unconnected" listeners (common for DHCP, NTP-like clients, `chronyd` control port).

**Reading it left to right:** `-l` with UDP still shows sockets that receive datagrams without an established connection concept.

**The story:** Auditors care about **LISTEN** rows — not every ephemeral client port in `ESTAB`.

**Expected output:**

```text
State  Recv-Q Send-Q Local Address:Port Peer Address:Port
LISTEN 0      128    0.0.0.0:22         0.0.0.0:*
LISTEN 0      128    127.0.0.1:631      0.0.0.0:*
State  Recv-Q Send-Q Local Address:Port Peer Address:Port
UNCONN 0      0      127.0.0.1:323      0.0.0.0:*
UNCONN 0      0      0.0.0.0:68         0.0.0.0:*
```

**Switches**

| Token | Meaning |
|---|---|
| `-tln4` | TCP listen, numeric, IPv4 |
| `-uln4` | UDP listen-ish view, numeric, IPv4 |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| Empty UDP table | Normal on stripped images — compare Task 2 |
| `LISTEN` on `127.0.0.1` only | Service intentionally local-only — not LAN exposed |

---

### Task 4 — Map processes to ports with `sudo ss -tulnp4`

**Purpose:** Attach **PID / command** names to listening sockets — requires elevated privileges for full mapping.

```bash
sudo ss -tulnp4 | head -n 20
```

**Human-Readable Breakdown:** Show TCP+UDP listeners with numeric ports, IPv4, and process column — first 20 lines.

**Reading it left to right:** `users:(("name",pid=...,fd=...))` may list threads and file descriptors — parse the PID for `systemctl status PID`.

**The story:** This is how you win **port 80 already in use** wars without `lsof` installed.

**Expected output:**

```text
Netid State  Recv-Q Send-Q Local Address:Port Peer Address:Port Process
udp   UNCONN 0      0      127.0.0.1:323      0.0.0.0:*    users:(("chronyd",pid=743,fd=5))
tcp   LISTEN 0      128    0.0.0.0:22         0.0.0.0:*    users:(("sshd",pid=812,fd=3))
tcp   LISTEN 0      128    127.0.0.1:631      0.0.0.0:*    users:(("cupsd",pid=814,fd=7))
...
```

**Switches**

| Token | Meaning |
|---|---|
| `-p` | Show owning process when permitted |
| `-tulnp4` | Combined listener inventory shortcut |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| Process column shows `-` | Run with `sudo` or socket owned by other user NS |
| Names show as `users:(("sshd",pid=812,fd=3),pid=812,fd=3)` | Normal duplication — read first tuple |

---

### Task 5 — Precision filter: prove `sshd` owns TCP/22 with socket expression

**Purpose:** Use `ss` filtering instead of grepping blindly.

```bash
sudo ss -tlnp4 sport = :22
ps -p $(ss -tlnp4 sport = :22 | awk '/users:/{print $NF}' | sed -n 's/.*pid=\([0-9]*\).*/\1/p' | head -n1) -o pid,cmd
```

**Human-Readable Breakdown:** List only listeners on local port 22, then parse PID heuristically for `ps` display — illustrates automation thinking.

**Reading it left to right:** `sport = :22` is modern `ss` syntax for local port filter. The `awk`/`sed` pipeline is illustrative; in production prefer `systemctl status sshd`.

**The story:** Filters keep **classes quiet** — important when a host has 40,000 sockets.

**Expected output:**

```text
State  Recv-Q Send-Q Local Address:Port Peer Address:Port Process
LISTEN 0      128    0.0.0.0:22         0.0.0.0:*    users:(("sshd",pid=812,fd=3))
    PID CMD
    812 /usr/sbin/sshd -D [listener] 0 of 10-100 startups
```

**Switches**

| Token | Meaning |
|---|---|
| `sport = :22` | Filter local source port 22 |
| `ps -p PID -o pid,cmd` | Confirm command line |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| Filter matches nothing | SSH on different port — inspect `sshd_config` |
| `awk` empty | SELinux / permission — rerun with `sudo` |

---

### Task 6 — Capstone: capture listener inventory to `/root/listeners.txt` and verify SSH exposure

**Task statement:** *"Run `ss -tuna4` and save the full output to `/root/listeners.txt`. From that file, confirm that TCP port 22 is in `LISTEN` on `0.0.0.0` or `::` and note the owning process. Remove the artifact afterward."*

**Purpose:** Produce a **durable inventory** suitable for grading scripts and security reviews.

```bash
sudo -i
ss -tuna4 | tee /root/listeners.txt
wc -l /root/listeners.txt
grep -E ':22\b' /root/listeners.txt
sudo ss -tlnp4 sport = :22
```

**Human-Readable Breakdown:** Capture complete IPv4 TCP+UDP numeric socket listing, count lines, grep for port 22 tokens, then show precise listener row with PID.

**Layer stack you inspected:**

```text
systemd → starts sshd → sshd calls listen(22) → kernel exposes LISTEN socket row in `ss`
```

**The story:** This is the **post-configuration proof** you attach after hardening SSH or opening firewalld services.

**Expected output:**

```text
Netid State  Recv-Q Send-Q Local Address:Port  Peer Address:Port Process
...
tcp   LISTEN 0      128    0.0.0.0:22          0.0.0.0:*    users:(("sshd",pid=812,fd=3))
...
37 /root/listeners.txt
tcp   LISTEN 0      128    0.0.0.0:22          0.0.0.0:*
State  Recv-Q Send-Q Local Address:Port Peer Address:Port Process
LISTEN 0      128    0.0.0.0:22         0.0.0.0:*    users:(("sshd",pid=812,fd=3))
```

**Cleanup**

```bash
rm -f /root/listeners.txt
```

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `tee` permission denied | Run `sudo -i` first |
| Port 22 not listed | SSH not installed — `dnf install openssh-server` then `systemctl enable --now sshd` |
| Huge file on busy node | Use `ss -tlnp4` instead of `-a` for listener-only capture |

---

## 🔍 Listening Socket Decision Guide

```
Something should be listening — is it?
  │
  ├── "Quick listener sweep"
  │       └── ✅ `ss -tln` and `ss -uln`
  │
  ├── "Which PID?"
  │       └── ✅ `sudo ss -tulnp`
  │
  ├── "Is it IPv4 or IPv6 only?"
  │       └── ✅ Compare `0.0.0.0` vs `::` rows — may need `-6`
  │
  ├── "Port conflict on start"
  │       └── ✅ `sudo ss -tlnp sport = :PORT`
  │
  └── "Is it firewall vs no listener?"
          └── ✅ If no `LISTEN` row, firewalld is not the first problem
```

---

## ✅ Lab Checklist (6 Tasks)

- [ ] 01 `ss -s` summary and peek at `ss -ant`
- [ ] 02 Run `ss -tuna4` and read Netid/State columns
- [ ] 03 Split TCP/UDP listener views (`-tln4`, `-uln4`)
- [ ] 04 Map listeners to processes with `sudo ss -tulnp4`
- [ ] 05 Filter `sport = :22` and confirm PID with `ps`
- [ ] 06 Capstone save `/root/listeners.txt`, verify SSH, cleanup

---

## ⚠️ Common Pitfalls

| Mistake | Symptom | Fix |
|---|---|---|
| Omitting `-n` | Slow `ss` | Always `-n` in scripts |
| Confusing UDP `UNCONN` | "Not listening?" | UDP has no LISTEN state like TCP |
| Running `-p` without sudo | Blank Process | Elevate privileges |
| Grepping `:22` in IPv6 | Missed braces | Also check `:::22` forms with `-6` |
| Assuming `netstat -tulpen` | Deprecated path | Use `ss` flags instead |

---

## 🎯 Career & Interview Strategy

**RHCSA candidate**
- Memorize **`ss -tlnp`** as the post-restart check after enabling any network-facing unit.

**RHCE candidate**
- Pair `ss` checks with `firewall-cmd --list-services` — listeners and allowed ports differ.

**SRE / Platform interview**
- Explain why **TIME-WAIT** sockets do not imply a listening service — state machine literacy.

**DevOps**
- Document expected listener sets per image version — drift detection in CMDB.

**AI / MLOps**
- Before opening multi-user notebook servers, prove bind address is `127.0.0.1` not `0.0.0.0`.

---

## 🔗 Related Labs

| Lab | Connection |
|---|---|
| Lab 31 — Configure a Static IP Address | L3 correctness before debugging listeners |
| Lab 32 — Check Network Connectivity | Proves paths to remote listeners |
| Lab 33 — Display IP and Routing Info | Explains which local IP answers `0.0.0.0` binds |
| Lab 35 — Text-Based Network Config `nmtui` | Brings interfaces `UP` so sockets can bind |

---

## 👤 Author

**Kelvin R. Tobias**
[kelvinintech.com](https://kelvinintech.com) · [GitHub](https://github.com/kelvintechnical) · [LinkedIn](https://www.linkedin.com/in/kelvin-r-tobias-211949219)
