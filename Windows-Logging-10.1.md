# Wazuh + Active Directory + VyOS Lab Journal

## Lab Setup Overview

This lab focused on deploying Active Directory Domain Services (AD DS) and Wazuh agents across Windows systems in a segmented network using VyOS firewalls. Documenting the process, issues encountered, and resolutions.

---

# Active Directory Setup

## Steps
- Installed **Active Directory Domain Services** role on `mgmt02`.
- Promoted `mgmt02` to a Domain Controller.
- Domain name created: `yourdomain.local`
- Restarted after configuration.

## Client Join
- Joined `wks1` (Windows workstation) to the domain.
- Created a new domain user: `yourname-user@yourdomain.local`
- Verified domain join:
  - Ran `whoami` and `ipconfig /all` on `wks1`.


---

# Wazuh Installation (Windows Systems)

## General Installation
- Used Wazuh official deployment method.
- Deployment command:

```powershell
Invoke-WebRequest -Uri https://packages.wazuh.com/4.x/windows/wazuh-agent-4.3.11-1.msi -OutFile ${env:tmp}\wazuh-agent-4.3.11.msi
msiexec.exe /i ${env:tmp}\wazuh-agent-4.3.11.msi /q WAZUH_MANAGER='172.16.50.5' WAZUH_REGISTRATION_SERVER='172.16.50.5' WAZUH_AGENT_GROUP='Windows'
```

- After install, started the service:

```powershell
NET START WazuhSvc
```

## Special Case - MGMT Machine (mgmt02)
- MGMT lacked direct internet access.
- Solved by manually transferring installer:
  - Uploaded installer to a webserver.
  - Accessed the link from `mgmt02` using copy/paste via VMware Workstation.

---

# Wazuh Agent Registration

## Registration Attempts
- Used:

```powershell
& "C:\Program Files (x86)\ossec-agent\agent-auth.exe" -m 172.16.50.5 -A mgmt02-cam
```

- Initial failures:
  - `Unable to connect to Auth service at 172.16.50.5:1515`

## Investigation
- Verified Wazuh Manager was listening on **port 1515** (`ss -tuln`).
- Checked VyOS firewall logs.
  - Found packets **being dropped** on attempts to reach port 1515.
![image](https://github.com/user-attachments/assets/509e7c19-8935-4e27-ac12-d92dd047e060)


## Final Fix
- Opened **port 1515** from all relevant zones to DMZ:
  - LAN-to-DMZ
  - MGMT-to-DMZ
- Created explicit VyOS firewall rules:

```bash
set firewall name LAN-to-DMZ rule X description 'Allow Wazuh Registration'
set firewall name LAN-to-DMZ rule X action 'accept'
set firewall name LAN-to-DMZ rule X protocol 'tcp'
set firewall name LAN-to-DMZ rule X source address '172.16.150.0/24'
set firewall name LAN-to-DMZ rule X destination address '172.16.50.5'
set firewall name LAN-to-DMZ rule X destination port '1515'

set firewall name MGMT-to-DMZ rule X description 'Allow Wazuh Registration'
set firewall name MGMT-to-DMZ rule X action 'accept'
set firewall name MGMT-to-DMZ rule X protocol 'tcp'
set firewall name MGMT-to-DMZ rule X source address '172.16.200.0/28'
set firewall name MGMT-to-DMZ rule X destination address '172.16.50.5'
set firewall name MGMT-to-DMZ rule X destination port '1515'
```

---

# Major Issues Faced

## Wazuh Dashboard Access
- Initially unable to access Wazuh dashboard.
- SSL mismatch suspected.
- Realized Wazuh dashboard binds HTTPS on **port 443**, not **5601**.
- Adjusted firewall and verified services were listening.

## Agent Registration Fluke
- After troubleshooting, **wks1** magically appeared as registered after a jumpbox reset.
- No clean technical solution identified for wks1 agent appearance — logged as an unexplained fluke.

---

# Deliverable Summary

## Deliverable 1
- Active Directory setup complete.
- Domain user login verified.
![image](https://github.com/user-attachments/assets/d3a75c1f-1ce9-44bc-85aa-5d551e890d07)

## Deliverable 2
- Wazuh agents installed on wks1 and mgmt02.
- Agents assigned to "Windows" group.
![image](https://github.com/user-attachments/assets/75b85f1d-22e8-4ce4-8dfa-8000330c884c)

## Deliverable 3-7
- (Tests to be conducted individually per lab instructions.)
  - Successful login event tracking.
  - Failed login detection.
  - RDP session validation.
  - Firewall and DHCP troubleshooting logged separately.

---

# Lessons Learned

- Firewall visibility is everything. **Firewall logs solved 90% of unknown issues**.
- Wazuh relies heavily on specific ports open bi-directionally.
- Minor mistakes in netplan or firewall rules cause cascade failures later.
- Persistence through troubleshooting leads to unexpected victories.
---


**Authors:** _C.J._ _K.Z_ _M.M_
