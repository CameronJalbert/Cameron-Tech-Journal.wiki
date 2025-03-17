FW MGMT
```bash
set interfaces ethernet eth0 address '172.16.150.3/24'
set interfaces ethernet eth0 description 'SEC350-LAN'
set interfaces ethernet eth1 address '172.16.200.2/28'
set interfaces ethernet eth1 description 'SEC350-MGMT'

set protocols rip interface eth0
set protocols rip network '172.16.200.0/28'
set protocols static route 0.0.0.0/0 next-hop 172.16.150.2

set service dns forwarding allow-from '172.16.200.0/28'
set service dns forwarding listen-address '172.16.200.2'

set service ssh listen-address '0.0.0.0'

set system config-management commit-revisions '100'
set system host-name 'fw-mgmt'
set system name-server '172.16.150.2'

```
FIREWALL 01
```bash
set interfaces ethernet eth0 address '10.0.17.118/24'
set interfaces ethernet eth0 description 'SEC350-LAN'
set interfaces ethernet eth1 address '172.16.50.2/29'
set interfaces ethernet eth1 description 'Cam-DMZ'
set interfaces ethernet eth2 address '172.16.150.2/24'
set interfaces ethernet eth2 description 'Cam-LAN'

set nat source rule 10 description 'NAT FROM DMZ TO WAN'
set nat source rule 10 outbound-interface 'eth0'
set nat source rule 10 source address '172.16.50.0/29'
set nat source rule 10 translation address 'masquerade'

set nat source rule 11 description 'NAT FROM LAN TO WAN'
set nat source rule 11 outbound-interface 'eth0'
set nat source rule 11 source address '172.16.150.0/24'
set nat source rule 11 translation address 'masquerade'

set nat source rule 12 description 'NAT FROM MGMT TO WAN'
set nat source rule 12 outbound-interface 'eth0'
set nat source rule 12 source address '172.16.200.0/28'
set nat source rule 12 translation address 'masquerade'

set protocols rip interface eth2
set protocols rip network '172.16.50.0/29'
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2

set service dns forwarding allow-from '172.16.50.0/29'
set service dns forwarding allow-from '172.16.150.0/24'
set service dns forwarding listen-address '172.16.50.2'

set service ssh listen-address '0.0.0.0'

set system host-name 'fwl-cam'
set system name-server '10.0.17.2'
```
