
# Gloin External Exploitation Lab

## Deliverable 1 – Exploitation Notes

### Target IP Address

To find live hosts on the Shire network I ran an Nmap ping sweep:

```bash
sudo nmap -sn 10.0.5.0/24 --dns-servers 10.0.5.22
````

From the results, the target for this lab was:

* **gloin.shire.org – 10.0.5.31**

<img width="557" height="463" alt="image" src="https://github.com/user-attachments/assets/793769c4-d51f-4194-b376-9d2d4b0723e8" />

---

### Open Ports

I then scanned the target directly with service and OS detection:

```bash
sudo nmap -A 10.0.5.31 --dns-servers 10.0.5.22
```

Nmap reported the following key services:

* **Port 22/tcp:** OpenSSH 7.7 (protocol 2)
* **Port 443/tcp:** Apache httpd 2.4.51 (Win64), OpenSSL 1.1.1l, PHP 7.3.31
* **Port 3389/tcp:** Microsoft Terminal Services (RDP)
* **OS:** Microsoft Windows Server 2019

<img width="620" height="544" alt="image" src="https://github.com/user-attachments/assets/65a59aed-1c3a-4d5e-bd4a-616c82ecdbf5" />

---

### Discovered Vulnerability

* Port 443: Apache httpd 2.4.51 (Win64), OpenSSL 1.1.1l, PHP 7.3.31
* Port 22: OpenSSH 7.7 protocol 2
* Port 3389: Microsoft Terminal Services (RDP)
* OS: Microsoft Windows Server 2019

Nmap automatically found and exploited an RDP-related issue to pull **NTLM info** from the RDP service, exposing additional information about the system.

---

### How I Achieved a Foothold

I used `dirb` against the web app to look for hidden directories:

```bash
dirb https://10.0.5.31/entrance_exam/
```

This scan revealed multiple directories, including an **admin area** and a **database-related directory**, which became useful later.

<img width="417" height="270" alt="image" src="https://github.com/user-attachments/assets/d7a1495c-1241-44a1-bc43-af999eb940d2" />

---

### Admin Hash and Password

While exploring application data, I found a stored hash for the admin account.

* Username: `admin`
* Hash type: **MD5**
* Cracked password: **Moria2Featon6**

<img width="250" height="64" alt="image" src="https://github.com/user-attachments/assets/136099c6-d6c6-4687-9fd7-43e1b8e0c915" />

---

### How I Achieved Root / Administrative Compromise

With valid credentials in hand, I connected over SSH as Administrator:

```bash
ssh administrator@10.0.5.31
```

Using the cracked password allowed me to log in with full administrative privileges.

<img width="215" height="31" alt="image" src="https://github.com/user-attachments/assets/22b96c8a-8ff2-4f2f-bddb-ba52c3738ceb" />


---

### User Flag

```powershell
PS C:\Users\gloin> cat .\user-flag.txt
3eb419b6-813d-4fcf-995e-b0b960c83457
```

* **User flag:** `3eb419b6-813d-4fcf-995e-b0b960c83457`

<img width="347" height="44" alt="image" src="https://github.com/user-attachments/assets/5c6a918e-8457-4403-ac03-53bb4ab41fc9" />


---

### Root Flag

```powershell
PS C:\Users\Administrator> cat .\root-flag.txt
a7ce6b81-8c2b-4b67-931b-838d6e88cd95
```

* **Root flag:** `a7ce6b81-8c2b-4b67-931b-838d6e88cd95`

<img width="429" height="46" alt="image" src="https://github.com/user-attachments/assets/67d8d88f-21ef-4832-9465-c302cb74424b" />


---

### Mitigation Thoughts

* Lock down or remove public RDP and SSH exposure; require VPN or internal-only access.
* Patch and harden Apache/PHP, OpenSSH, and Windows Server 2019.
* Stop storing passwords as MD5; use modern password hashing with strong password policies.
* Restrict access to admin and database directories and avoid leaving credential artifacts in web-accessible locations.

---

## Deliverable 2 – Reflection

**GitHub Link:**
`<insert your repo or wiki link here>`

**What gave me trouble?**
Finding artifacts that were actually useful for exploiting the target.

**What did I need help with?**
Nothing really.
