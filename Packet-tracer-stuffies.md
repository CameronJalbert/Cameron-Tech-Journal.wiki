**Tech Journal: Cisco Network Configuration**

For **VLANs, DHCP, NAT, and PAT** on Cisco devices. It includes **switch and router setup**, **troubleshooting commands**, and **Packet Tracer simulations**.

---

## **1. Cisco Router &amp; Switch Basics**
### **Modes of Operation**
- **User EXEC Mode (`Switch&gt;`):** Default mode with limited access.
  ```sh
  Switch&gt;
</code></pre>
<ul>
<li><strong>Privileged EXEC Mode (<code inline="">Switch#</code>):</strong> Enables advanced commands.
<pre><code class="language-sh">Switch&gt; enable
</code></pre>
</li>
<li><strong>Global Configuration Mode (<code inline="">Switch(config)#</code>):</strong> Used for device-wide settings.
<pre><code class="language-sh">Switch# configure terminal
</code></pre>
</li>
<li><strong>Interface Configuration Mode (<code inline="">Switch(config-if)#</code>):</strong> Used for VLANs and ports.
<pre><code class="language-sh">Switch(config)# interface FastEthernet 0/1
</code></pre>
</li>
</ul>
<hr>
<h2><strong>2. VLAN &amp; Trunk Configuration</strong></h2>
<h3><strong>Creating VLANs</strong></h3>
<pre><code class="language-sh">Switch(config)# vlan 100
Switch(config-vlan)# name FacStaff
Switch(config-vlan)# exit
</code></pre>
<p>Verify VLANs:</p>
<pre><code class="language-sh">Switch# show vlan brief
</code></pre>
<h3><strong>Assigning VLANs to Ports (Access Mode)</strong></h3>
<pre><code class="language-sh">Switch(config)# interface FastEthernet 0/10
Switch(config-if)# switchport mode access
Switch(config-if)# switchport access vlan 100
Switch(config-if)# exit
</code></pre>
<h3><strong>Configuring Trunk Ports</strong></h3>
<pre><code class="language-sh">Switch(config)# interface FastEthernet 0/1
Switch(config-if)# switchport mode trunk
Switch(config-if)# switchport trunk allowed vlan 100,110,130,140
Switch(config-if)# exit
</code></pre>
<p>Verify Trunks:</p>
<pre><code class="language-sh">Switch# show interfaces trunk
</code></pre>
<h3><strong>Assigning Gateways to VLANs</strong></h3>
<pre><code class="language-sh">Switch(config)# ip routing  # Enables routing on multilayer switches
Switch(config)# interface vlan 100
Switch(config-if)# ip address 10.25.100.1 255.255.255.0
Switch(config-if)# no shutdown
</code></pre>
<hr>
<h2><strong>3. DHCP Configuration</strong></h2>
<h3><strong>Creating DHCP Pools</strong></h3>
<pre><code class="language-sh">Switch(config)# ip dhcp pool FacStaff
Switch(dhcp-config)# network 10.25.100.0 255.255.255.0
Switch(dhcp-config)# default-router 10.25.100.1
Switch(dhcp-config)# dns-server 0.0.0.0
Switch(dhcp-config)# lease 7
Switch(dhcp-config)# exit
</code></pre>
<p>Repeat for other VLANs (Student, Lab1, Lab2).</p>
<h3><strong>Setting DHCP Helper Addresses</strong></h3>
<pre><code class="language-sh">Switch(config)# interface vlan 100
Switch(config-if)# ip helper-address 10.25.1.10  # Replace with actual DHCP server IP
Switch(config-if)# exit
</code></pre>
<hr>
<h2><strong>4. Static NAT Configuration</strong></h2>
<h3><strong>Overview</strong></h3>
<p>Static NAT permanently maps a <strong>private IP</strong> to a <strong>public IP</strong>, allowing internal hosts (e.g., web servers) to be accessed from external networks.</p>
<h3><strong>Example Network Setup</strong></h3>
<ul>
<li><strong>Web Server Private IP:</strong> <code inline="">10.0.0.2</code></li>
<li><strong>Public IP for Web Server:</strong> <code inline="">50.0.0.1</code></li>
<li><strong>Router 1 (R1) Internal Interface:</strong> <code inline="">10.0.0.1</code></li>
<li><strong>Router 1 (R1) External Interface:</strong> <code inline="">20.0.0.2</code></li>
<li><strong>Client PC (External Network):</strong> <code inline="">30.0.0.2</code></li>
</ul>
<h4><strong>Network Diagram</strong></h4>
<pre><code>(Client) 30.0.0.2 ---- (R0) 30.0.0.1 ---- 20.0.0.1 (WAN) 20.0.0.2 ---- (R1) 10.0.0.1 ---- 10.0.0.2 (Web Server)
</code></pre>
<h3><strong>Configuration</strong></h3>
<h4><strong>Router 1 (R1)</strong></h4>
<pre><code class="language-sh">R1(config)# interface fastethernet 0/0
R1(config-if)# ip address 10.0.0.1 255.0.0.0
R1(config-if)# ip nat inside
R1(config-if)# exit

R1(config)# interface serial 0/0/0
R1(config-if)# ip address 20.0.0.2 255.0.0.0
R1(config-if)# ip nat outside
R1(config-if)# exit
</code></pre>
<h4><strong>Configure Static NAT Mapping</strong></h4>
<pre><code class="language-sh">R1(config)# ip nat inside source static 10.0.0.2 50.0.0.1
</code></pre>
<p>Test by pinging <code inline="">50.0.0.1</code> from an external PC (<code inline="">30.0.0.2</code>).</p>
<hr>
<h2><strong>5. PAT (Port Address Translation) Configuration</strong></h2>
<h3><strong>Overview</strong></h3>
<p>PAT allows multiple internal devices to share <strong>one public IP</strong> using <strong>different port numbers</strong>.</p>
<h3><strong>Example Setup</strong></h3>
<ul>
<li><strong>Private Network:</strong> <code inline="">192.168.0.0/24</code></li>
<li><strong>Public IP for NAT (PAT):</strong> <code inline="">30.0.0.120</code></li>
<li><strong>Router 1 (NAT Device) Internal Interface:</strong> <code inline="">192.168.0.1</code></li>
<li><strong>Router 1 (NAT Device) External Interface:</strong> <code inline="">30.0.0.1</code></li>
</ul>
<h4><strong>Network Diagram</strong></h4>
<pre><code>(Clients) 192.168.0.X ---- (R1) 192.168.0.1 ---- 30.0.0.1 ---- (R2) 30.0.0.2 ---- 20.0.0.2 (Server)
</code></pre>
<h3><strong>Configuration</strong></h3>
<h4><strong>Router 1 (R1)</strong></h4>
<pre><code class="language-sh">R1(config)# interface fastethernet 0/0
R1(config-if)# ip address 192.168.0.1 255.255.255.0
R1(config-if)# ip nat inside
R1(config-if)# exit

R1(config)# interface serial 0/0/0
R1(config-if)# ip address 30.0.0.1 255.0.0.0
R1(config-if)# ip nat outside
R1(config-if)# exit
</code></pre>
<h4><strong>Enable PAT</strong></h4>
<pre><code class="language-sh">R1(config)# ip nat pool test 30.0.0.120 30.0.0.120 netmask 255.0.0.0
R1(config)# access-list 1 permit 192.168.0.0 0.0.0.255
R1(config)# ip nat inside source list 1 pool test overload
</code></pre>
<h4><strong>Verification</strong></h4>
<pre><code class="language-sh">R1# show ip nat translations
</code></pre>
<p><strong>Example Output:</strong></p>
<pre><code>Pro Inside Global     Inside Local       Outside Local      Outside Global
icmp 30.0.0.120:1     192.168.0.7:1      20.0.0.2:1         20.0.0.2:1
icmp 30.0.0.120:2     192.168.0.8:2      20.0.0.2:2         20.0.0.2:2
</code></pre>
<p>If output is visible, <strong>PAT is working</strong>.</p>
<hr>
<h2><strong>6. Packet Tracer: Simulation Mode &amp; Protocol Filters</strong></h2>
<h3><strong>Using Simulation Mode</strong></h3>
<ol>
<li><strong>Go to Packet Tracer → Click "Simulation" mode</strong></li>
<li><strong>Choose Events</strong>: ICMP, HTTP, or any other protocol.</li>
<li><strong>Observe NAT Translations</strong>:
<ul>
<li>Try <strong>pinging an external server</strong> (<code inline="">20.0.0.2</code>) from a <strong>PC in 192.168.0.x</strong>.</li>
<li>Observe <strong>PAT assigning unique ports</strong>.</li>
</ul>
</li>
</ol>
<h3><strong>Using Protocol Filters</strong></h3>
<ul>
<li><strong>Go to Simulation Mode</strong></li>
<li><strong>Click "Edit Filters"</strong></li>
<li>Select <strong>ICMP, TCP, HTTP</strong> to see relevant packets.</li>
</ul>
<hr>
<h2><strong>7. Summary</strong></h2>

Feature | Static NAT | PAT (Port Address Translation)
-- | -- | --
Purpose | Maps 1 private IP to 1 public IP | Maps multiple private IPs to 1 public IP using ports
Best For | Hosting services | Sharing a single public IP
Scalability | Low | High


