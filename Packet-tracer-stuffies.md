**Tech Journal Entry for Lab 2-1 Subnet Design**


## Commands to Navigate Different Modes on a Cisco Switch/Router
Cisco devices have different operational modes for configuration:

- **User EXEC Mode (`Switch>`):** Default mode with limited access.
  ```sh
  Switch>
  ```
- **Privileged EXEC Mode (`Switch#`):** Enables advanced commands.
  ```sh
  Switch> enable
  ```
- **Global Configuration Mode (`Switch(config)#`):** Used for device-wide settings.
  ```sh
  Switch# configure terminal
  ```
- **Interface Configuration Mode (`Switch(config-if)#`):** Used for VLANs and ports.
  ```sh
  Switch(config)# interface FastEthernet 0/1
  ```

## Commands to Create VLANs on a Switch
Creating VLANs organizes the network into separate broadcast domains.

```sh
Switch(config)# vlan 100
Switch(config-vlan)# name FacStaff
Switch(config-vlan)# exit
```
To verify VLANs:
```sh
Switch# show vlan brief
```

## Setting Access and Trunk Ports on a Switch
### **Assigning VLANs to Ports (Access Mode)**
Used for connecting end-user devices to a specific VLAN.
```sh
Switch(config)# interface FastEthernet 0/10
Switch(config-if)# switchport mode access
Switch(config-if)# switchport access vlan 100
Switch(config-if)# exit
```

### **Configuring Trunk Ports (For VLAN Tagging)**
Used to pass multiple VLANs between switches.
```sh
Switch(config)# interface FastEthernet 0/1
Switch(config-if)# switchport mode trunk
Switch(config-if)# switchport trunk allowed vlan 100,110,130,140
Switch(config-if)# exit
```
To verify:
```sh
Switch# show interfaces trunk
```
### Assinging Gateways to Vlans

```sh
(config)ip routing # (turns on routing on multilayer switches)
(config)interface vlan 100 # (brings you into vlan interface config mode)
(config-if)ip address 10.25.100.1 255.255.255.0 # (set the ip address of 10.25.100.1 for vlan 100 on a routing switch)
(config-if) no shutdown # This makes it so that this saves even on shutdown.
# NOTE: This only needs to be set on the router-switch acting as the gateway for the vlan
```

## Configuring Interfaces in Ranges
This allows multiple ports to be configured simultaneously.

```sh
Switch(config)# interface range FastEthernet 0/4 - 12
Switch(config-if-range)# switchport mode access
Switch(config-if-range)# switchport access vlan 100
Switch(config-if-range)# exit
```
```sh
Switch(config)# interface range FastEthernet 0/13 - 20
Switch(config-if-range)# switchport mode access
Switch(config-if-range)# switchport access vlan 110
Switch(config-if-range)# exit
```
### Configure the DHCP Server

* Add a generic server and set up its gateway and IP. 
* Go to the Services tab and enable DHCP
* Change the Start Address of serverPool to 100 in the last octet(If you use it)
* serverPool is the Default Pool and cannot be removed. 
* You will use this pool for VLAN 1 Management

* Create a Pool for each of your FacStaff, Student, Lab1, and Lab2 VLANs
* Default gateway is the router address for that VLAN (e.g. FacStaff, Student...)* 
* Leave DNS at 0.0.0.0
* Start IP address -the first IP that you want to assign (I suggest starting at 20,50, or 100)
* Subnet Mask for that VLAN- get this correct!
* Maximum Users - set this close to the requirements in your Subnet Table
* TFTP leave at 0.0.0.0
### Setting DHCP per VLAN and listing the server that provides the server
![image](https://github.com/user-attachments/assets/3f343c63-83c4-44fe-a9d5-70120a4335af)

---
**Tech Journal Entry for Lab 2-1 Subnet Design**

## Commands to Navigate Different Modes on a Cisco Switch/Router
Cisco devices have different operational modes for configuration:

- **User EXEC Mode (`Switch>`):** Default mode with limited access.
  ```sh
  Switch>
  ```
- **Privileged EXEC Mode (`Switch#`):** Enables advanced commands.
  ```sh
  Switch> enable
  ```
- **Global Configuration Mode (`Switch(config)#`):** Used for device-wide settings.
  ```sh
  Switch# configure terminal
  ```
- **Interface Configuration Mode (`Switch(config-if)#`):** Used for VLANs and ports.
  ```sh
  Switch(config)# interface FastEthernet 0/1
  ```

## Commands to Create VLANs on a Switch
Creating VLANs organizes the network into separate broadcast domains.

```sh
Switch(config)# vlan 100
Switch(config-vlan)# name FacStaff
Switch(config-vlan)# exit
```
To verify VLANs:
```sh
Switch# show vlan brief
```

## Setting Access and Trunk Ports on a Switch
### **Assigning VLANs to Ports (Access Mode)**
Used for connecting end-user devices to a specific VLAN.
```sh
Switch(config)# interface FastEthernet 0/10
Switch(config-if)# switchport mode access
Switch(config-if)# switchport access vlan 100
Switch(config-if)# exit
```

### **Configuring Trunk Ports (For VLAN Tagging)**
Used to pass multiple VLANs between switches.
```sh
Switch(config)# interface FastEthernet 0/1
Switch(config-if)# switchport mode trunk
Switch(config-if)# switchport trunk allowed vlan 100,110,130,140
Switch(config-if)# exit
```
To verify:
```sh
Switch# show interfaces trunk
```

## Assigning Gateways to VLANs

```sh
Switch(config)# ip routing  # Enables routing on multilayer switches
Switch(config)# interface vlan 100
Switch(config-if)# ip address 10.25.100.1 255.255.255.0
Switch(config-if)# no shutdown
```
> **Note:** This only needs to be set on the router-switch acting as the gateway for the VLAN.

## Configuring Interfaces in Ranges
Allows multiple ports to be configured simultaneously.

```sh
Switch(config)# interface range FastEthernet 0/4 - 12
Switch(config-if-range)# switchport mode access
Switch(config-if-range)# switchport access vlan 100
Switch(config-if-range)# exit
```
```sh
Switch(config)# interface range FastEthernet 0/13 - 20
Switch(config-if-range)# switchport mode access
Switch(config-if-range)# switchport access vlan 110
Switch(config-if-range)# exit
```

## Configuring a DHCP Server

### **Creating DHCP Pools**
```sh
Switch(config)# ip dhcp pool FacStaff
Switch(dhcp-config)# network 10.25.100.0 255.255.255.0
Switch(dhcp-config)# default-router 10.25.100.1
Switch(dhcp-config)# dns-server 0.0.0.0
Switch(dhcp-config)# lease 7
Switch(dhcp-config)# exit
```
> Repeat the above steps for each VLAN (Student, Lab1, Lab2).

### **Configuring DHCP Helper Addresses**
DHCP requests are broadcast-based and cannot cross routers without a helper address.

```sh
Switch(config)# interface vlan 100
Switch(config-if)# ip helper-address 10.25.1.10  # Replace with actual DHCP server IP
Switch(config-if)# exit
```
Repeat for each VLAN requiring DHCP.

## Console Access to Cisco MLS & Clearing Configuration

### **Accessing Console Mode**
```sh
# If connected via console cable
Switch>
Switch> enable
```

### **Clearing Configuration**
```sh
Switch# write erase
Switch# reload
```
> This will remove all configurations and reboot the switch.

## Configuring a Multilayer Switch (MLS)

```sh
Switch(config)# hostname East-Core-Switch
Switch(config)# ip routing
Switch(config)# vlan 100
Switch(config)# vlan 110
Switch(config)# vlan 130
Switch(config)# vlan 140
Switch(config)# interface vlan 100
Switch(config-if)# ip address 10.25.100.1 255.255.255.0
Switch(config-if)# no shutdown
```

### **Configuring Trunk Encapsulation for VLAN Tagging**
```sh
Switch(config)# interface FastEthernet 0/1
Switch(config-if)# switchport trunk encapsulation dot1q
Switch(config-if)# switchport mode trunk
Switch(config-if)# exit
```

## Troubleshooting & Verification

### **Checking VLAN Assignments**
```sh
Switch# show vlan brief
```

### **Checking Trunk Ports**
```sh
Switch# show interfaces trunk
```

### **Checking DHCP Leases**
```sh
Switch# show ip dhcp binding
```

### **Checking Interface Status**
```sh
Switch# show ip interface brief
```

### **Testing DHCP on a Client (Packet Tracer)**
On a workstation:
1. Set interface to DHCP mode.
2. Check assigned IP via:
   ```sh
   ipconfig /all
   ```
   or in Packet Tracer IP configuration.

> **If DHCP isn't working, check:**
> - That the VLAN interfaces are up (`show ip interface brief`)
> - That the helper address is set (`show run | include helper`)
> - That the DHCP server is running (`show ip dhcp binding`)

---
**End of Tech Journal Entry**

