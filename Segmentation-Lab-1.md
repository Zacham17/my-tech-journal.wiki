# Configure WKS01 
- On wks01, I created a new local administrator user in lusrmgr.msc
- In Network Connections, I change the network configuration of the LAN Network Adapter to be the following:
  - IP Address:  172.16.150.50
  - Netmask:  255.255.255.0
  - Gateway:  172.16.150.2
  - DNS:  172.16.150.2

# Configure fw-mgmt
- Before powering on fw-mgmt, I made sure to set the correct network interfaces as detailed below:
  - Network Adapter 1:  SEC350-01-LAN
  - Network Adapter 2:  SEC350-01-MGMT
- I booted up fw-mgmt, changed the hostname using ```set system host-name fw-mgmt-zachary```
- I set the network configuration for eth0 and eth1 using the following commands:
```
configure
set interfaces ethernet eth0 address '172.16.150.3/24'
set interfaces ethernet eth0 description 'SEC350-LAN'
set interfaces ethernet eth1 address '172.16.200.2/28'
set interfaces ethernet eth1 description 'SEC350-MGMT'
set protocols static route 0.0.0.0/0 next-hop 172.16.150.2
set service dns forwarding allow-from '172.16.200.0/28'
set service dns forwarding listen-address '172.16.200.2'
set service dns forwarding system
commit
save
```

# Configure mgmt02
- Before booting, I set Network Adapter 1 for SEC350-01-MGMT
- On wks01, I created a new local administrator user in lusrmgr.msc
- In Network Connections, I change the network configuration of the LAN Network Adapter to be the following:
  - IP Address:  172.16.200.11
  - Netmask:  255.255.255.240 (yes this is a /28)
  - Gateway:  172.16.200.2
  - DNS:  172.16.200.2

# RIP on fw1 and fw-mgmt
- On fw01, I enabled and configured RIP using the following commands:
```
configure
set protocols rip interface eth2
set protocols rip network '172.16.50.0/29'
commit
save
```
- On fw-mgmt, I enabled and configured RIP using the following commands:
```
configure
set protocols rip interface eth0
set protocols rip network '172.16.200.0/28'
commit
save
```

# Configure MGMT NAT traffic on fw01
- On fw01, I entered the following commands to configure NAT from the MGMT network to the LAN network:
```
configure
set nat source rule 30 description 'NAT FROM MGMT TO WAN'
set nat source rule 30 outbound-interface 'eth0'
set nat source rule 30 source address '172.16.200.0/28'
set nat source rule 30 translation address 'masquerade'
commit
save
```

