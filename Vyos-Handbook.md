
Be able to set up your VyOS system and configure basic firewall settings.

## 1. Introduction to VyOS

VyOS is an open-source network operating system based on Debian GNU/Linux. It provides a comprehensive platform for various network tasks, including routing, firewall management, VPN setup, and more.

## 2. Command Modes in VyOS

VyOS operates in two primary modes:

- **Operational Mode (`$` prompt):** Used for monitoring and troubleshooting. You can view system status, check logs, and execute non-configuration commands.

- **Configuration Mode (`#` prompt):** Used for making configuration changes. To enter this mode, type `configure` from the operational mode.

  ```bash
  vyos@vyos:~$ configure
  [edit]
  vyos@vyos:~#
  ```

  To exit configuration mode, type `exit`.

## 3. Basic System Configuration

Here are some fundamental commands to set up your VyOS system:

- **Set Hostname:**

  ```bash
  set system host-name <hostname>
  ```

- **Set Time Zone:**

  ```bash
  set system time-zone <Time/Zone>
  ```

- **Configure DNS Server:**

  ```bash
  set system name-server <DNS_IP_Address>
  ```
- **Deleting Preconfigured DHCP:**
   ```
    delete interfaces ethernet eth(x) address dhcp
   ```
- **Configure User Authentication:**


- **Enable SSH Service:**

  ```bash
  set service ssh port <port_number>
  ```

After making these changes, commit and save the configuration:

```bash
commit
save
```

## 4. Interface Configuration

Configuring network interfaces is crucial for system communication:

- **Assign IP Address to an Interface:**

  ```bash
  set interfaces ethernet eth0 address <IP_Address/CIDR>
  ```

- **Set Interface Description:**

  ```bash
  set interfaces ethernet eth0 description "Description"
  ```

- **Enable DHCP on an Interface:**

  ```bash
  set interfaces ethernet eth0 address dhcp
  ```

## 5. Firewall Configuration

VyOS uses a stateful firewall based on Linux's netfilter. You can define rules to control traffic flow through the system.

- **Create a Firewall Rule:**

  ```bash
  set firewall name <firewall_name> rule <rule_number> action <accept|drop|reject>
  set firewall name <firewall_name> rule <rule_number> source address <source_IP/CIDR>
  set firewall name <firewall_name> rule <rule_number> destination address <destination_IP/CIDR>
  set firewall name <firewall_name> rule <rule_number> protocol <protocol>
  set firewall name <firewall_name> rule <rule_number> destination port <port_number>
  ```

- **Apply Firewall to an Interface:**

  ```bash
  set interfaces ethernet eth0 firewall in name <firewall_name>
  ```

- **Set Default Action for Unmatched Traffic:**

  ```bash
  set firewall name <firewall_name> default-action <accept|drop|reject>
  ```

## 6. NAT Configuration

Network Address Translation (NAT) is essential for allowing internal devices to communicate with external networks:

- **Configure Source NAT (Masquerade):**

  ```bash
  set nat source rule <rule_number> outbound-interface eth0
  set nat source rule <rule_number> source address <internal_network_CIDR>
  set nat source rule <rule_number> translation address masquerade
  ```
### **DNS Forwarding:**

```bash
set service DNS forwarding listen-address (gateway)
set service DNS forwarding allow-from (desired network/cidr)
set service DNS forwarding system
```

## 7. Routing Configuration

Setting up routing ensures that traffic is directed correctly between networks:

- **Add a Static Route:**

  ```bash
  set protocols static route <destination_network/CIDR>(labs 0.0.0.0/0) next-hop <next_hop_IP>
  ```
  ```
  set system name-server (routers IP)
  ```
## 8. Committing and Saving Configuration

After making configuration changes, always commit and save:

```bash
commit
save
```

## 9. Viewing Configuration and System Information

- **Show Running Configuration:**

  ```bash
  show configuration
  ```

- **Show Interface Status:**

  ```bash
  run show interfaces
  ```

- **Show Routing Table:**

  ```bash
  run show ip route
  ```
set protocols rip interface eth2
#share routes to the DMZ
set protocols rip network 172.16.50.0/29
set protocols rip interface eth0
#share routes to the management network
set protocols rip network '172.16.200.0/28'

delete protocols rip interface eth2
delete protocols rip network 172.16.50.0/29


