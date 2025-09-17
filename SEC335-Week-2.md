# Host Discovery

---

## Overview

This page documents quick host-discovery approaches used during lab work. The goal was to identify which hosts in `10.0.5.2`–`10.0.5.50` are alive and save those addresses to files for later use.

Tools used:

* `ping` (classic ICMP echo)
* `fping` (parallelized ICMP probe tool)
* `nmap` (versatile network scanner; used `-sn` for host discovery)
* Shell utilities: `grep`, `awk`, `tee`, `seq`, `xargs`

---

## Prerequisites

* Run on Kali (or any Linux) with network access to the target range.
* `nmap` and `fping` may require `sudo` to use raw sockets for certain probe techniques. If a command fails or acts differently, retry with `sudo`.

---

## One-liners

### 1) Classic `ping` loop — writes alive IPs to `sweep.txt`

```bash
for i in {2..50}; do
  ping -c1 -W1 10.0.5.$i | grep -q "bytes from" && echo "10.0.5.$i";
done > sweep.txt
```

**`tee` variant (show + save):**

```bash
for i in {2..50}; do
  ping -c1 -W1 10.0.5.$i | grep -q "bytes from" && echo "10.0.5.$i";
done | tee sweep.txt
```

**Notes:**

* `-c1` sends one ping packet. `-W1` waits 1 second for a reply (adjust for your network).
* `grep -q "bytes from"` looks for the successful ping reply string and is distribution/language dependent (English `ping`). If your `ping` uses different output text, adapt the `grep` pattern.

### 2) `fping` (fast parallel ICMP) — writes alive IPs to `sweep2.txt`

```bash
sudo fping -a -g 10.0.5.2 10.0.5.50 -t 200 2>/dev/null > sweep2.txt
```

**`tee` variant (show + save):**

```bash
sudo fping -a -g 10.0.5.2 10.0.5.50 -t 200 2>/dev/null | tee sweep2.txt
```

**Notes:**

* `-g start end` expands the range.
* `-a` prints alive hosts only.
* `-t 200` sets timeout to 200 ms (tune to network conditions).
* `fping` prints timeout/unreachable messages to `stderr`, so `2>/dev/null` removes noise and leaves one IP per line on `stdout`.
* `sudo` may be required depending on system capabilities.

### 3) `nmap` host-discovery (`-sn`) — writes alive IPs to `sweep3.txt`

```bash
sudo nmap -n -sn 10.0.5.2-50 -oG - 2>/dev/null | awk '/Status: Up/ {print $2}' > sweep3.txt
```

**`tee` variant (show + save):**

```bash
sudo nmap -n -sn 10.0.5.2-50 -oG - 2>/dev/null | tee /dev/tty | awk '/Status: Up/ {print $2}' > sweep3.txt
```

**Notes:**

* `-sn` = host discovery only (no port scan).
* `-n` = skip DNS resolution.
* `-oG -` = output grepable format to stdout.
* `awk '/Status: Up/ {print $2}'` extracts the IP address from lines like: `Host: 10.0.5.21 ()\tStatus: Up`.
* `2>/dev/null` drops nmap’s stderr noise. If you want to debug, remove that redirection.
* `sudo` recommended: on Linux nmap will prefer ARP scans for L2 hosts when run with privileges.

---

## Breakdown of the commands (bit-by-bit)

### ping loop

* `for i in {2..50}; do ...; done` — loops through the numeric suffix for the IP.
* `ping -c1 -W1 10.0.5.$i` — send one ICMP echo (fast) and wait 1 second.
* `grep -q "bytes from"` — quiet grep that tests for the reply string.
* `&& echo "10.0.5.$i"` — print the IP only on success.
* `> sweep.txt` — redirect final output (overwrites).

### fping

* `sudo fping` — run as root for raw socket use.
* `-a` — print only alive hosts.
* `-g 10.0.5.2 10.0.5.50` — generate and probe the range.
* `-t 200` — timeout in ms.
* `2>/dev/null` — remove fping’s `stderr` noise (timeouts/unreachables go there).
* `> sweep2.txt` — save alive IPs.

### nmap

* `sudo nmap` — root often required for ARP-based discovery and raw probes.
* `-n` — skip DNS lookup to speed up results.
* `-sn` — host discovery only.
* `10.0.5.2-50` — the target range (nmap range shorthand).
* `-oG -` — grepable output to stdout.
* `2>/dev/null` — quiet noisy stderr messages.
* `awk '/Status: Up/ {print $2}'` — extract the IP from the `Status: Up` line.

---

## Observations & reflections

* **Ping vs fping:** On the wire both look the same — ICMP Echo Request/Reply. `fping` simply parallelizes/optimizes probes and is useful when scanning many addresses quickly.
* **nmap differences:** `nmap -sn` may use multiple probe types (ICMP echo, ICMP timestamp, TCP/UDP probes, or ARP when on the same L2). That can result in additional ICMP types and `Destination Unreachable` messages in packet captures. On local networks, privileged `nmap` uses ARP and is faster/more reliable for host discovery.
* **Permissions matter:** `sudo` gives nmap and fping the raw-socket privileges they need to use their full feature set and to default to ARP on local networks. If you run them without `sudo`, behavior may fall back to other probe types.
* **Timezone/language caveat for `grep`:** `ping` output strings can differ by locale. If `grep -q "bytes from"` fails for you, check `ping`'s response language and change the pattern (e.g., `grep -q "from"` or inspect `ping` output manually).
* **Timeout tuning:** Short timeouts (`-W1` / `-t 200`) speed the sweep but may drop slow hosts. For unreliable Wi-Fi or congested networks, increase the timeout.
* **`tee` usage:** `tee` is handy when you want to both observe the live results and save them. `tee filename` writes stdin to filename and passes it through to stdout.
* **Race conditions in parallel scans:** If you run truly parallel commands that write to the same file without using atomic append, you can cause interleaving. The one-liners here use single-process output redirection so they are safe. For heavy parallel tools (e.g., `xargs -P`), consider per-process temporary files and `sort -u` to merge.

---

## Quick troubleshooting

* If no hosts appear: confirm your machine’s IP and route. `ip a`, `ip route`.
* If `nmap` reports fewer hosts as "up" than `fping`: check if `nmap` used ARP (local) vs ICMP/TCP. Try `sudo nmap --send-ip -sn` (or run with `-Pn` to skip host discovery) to force different behaviors for debugging.
* If `fping` errors about privileges: run with `sudo`.
* Confirm your capture: use `tcpdump -i eth0 host 10.0.5.21 -w /tmp/cap.pcap` while running the scan, then open `/tmp/cap.pcap` in Wireshark and filter `arp or icmp`.



---

## References / Further reading

* `man nmap` — read about `-sn`, `-oG` and discovery options.
* `man fping` — see `-g`, `-a`, and `-t`.
* `man ping` — check `-c` and `-W` flags.
* `man tee`, `man awk`, `man grep` — quick references for text pipeline utilities.

---

## Scripts:
* [portscanner.sh](https://github.com/CameronJalbert/Cameron-Tech-Journal/blob/main/portscanner.sh)

