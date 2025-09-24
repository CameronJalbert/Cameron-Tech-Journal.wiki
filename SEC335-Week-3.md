# DNS Enumeration – Week 3


This lab focused on DNS enumeration techniques and using various tools to explore how DNS lookups, transfers, and scanning can reveal useful information about a network.

---

### nslookup (UDP vs TCP)

```bash
nslookup 10.0.5.21 10.0.5.22
nslookup -vc 10.0.5.21 10.0.5.22   # Force TCP
```

* Default = UDP/53
* `-vc` = Force TCP/53
* Useful in Wireshark to see efficiency differences.

---

### Custom Port Scanner (Bash)

Script loops through a subnet to detect open TCP/53 ports.
[portscannernew.sh📄](https://github.com/CameronJalbert/Cameron-Tech-Journal/blob/main/SEC335/week3/portscannernew.sh)

---

### DNS Resolver (Bash)

Performs reverse lookups across a /24 subnet using a specified DNS server.
[dns-resolver.sh📄](https://github.com/CameronJalbert/Cameron-Tech-Journal/blob/main/SEC335/week3/dns-resolver.sh)

---

###  Nmap (Skip Host Discovery + Greppable Output)

```bash
sudo nmap -Pn -p 53 --open -oG dns-servers2.txt 10.0.5.0/24
grep "/open/" dns-servers2.txt | awk '{print $2}' | sort -u
```

* `-Pn` → Skip host discovery
* `-p 53` → Only scan DNS port
* `--open` → Only show open ports
* `-oG` → Greppable output

---

###  Nmap List Scan (-sL)

```bash
sudo nmap -sL 10.0.5.0/24 --dns-server 10.0.5.22 | \
grep "Nmap scan report" | awk '{print $5, "(" $6 ")"}'
```

* `-sL` → List scan (no packets sent, just DNS resolution)
* `--dns-server` → Force queries through a specific DNS server

---

###  Zone Transfer Parsing

```bash
cat zt.txt | grep "A" | awk '{print $1 "\t" $5}' | grep -v ";"
```

* Filters only A records
* Prints hostname → IP mappings

---

###  External Resource

Used the public **zonetransfer.me** domain (maintained by DigiNinja) for practice:
[https://digi.ninja/projects/zonetransferme.php](https://digi.ninja/projects/zonetransferme.php)

---

###  Linked Work

* [dns-resolver.sh](https://github.com/CameronJalbert/Cameron-Tech-Journal/blob/main/SEC335/week3/dns-resolver.sh)
* [portscannernew.sh](https://github.com/CameronJalbert/Cameron-Tech-Journal/blob/main/SEC335/week3/portscannernew.sh)


