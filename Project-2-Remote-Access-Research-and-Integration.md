

```
set nat destination rule 30 description 'VPN'
set nat destination rule 30 destination port '50120'
set nat destination rule 30 inbound-interface 'eth0'
set nat destination rule 30 protocol 'udp'
set nat destination rule 30 translation address '172.16.50.4'
set nat destination rule 30 translation port '50120'
commit
save
```
```
set firewall name WAN-to-DMZ rule 30 action accept
set firewall name WAN-to-DMZ rule 30 description “VPN to jump”
set firewall name WAN-to-DMZ rule 30 destination address 172.16.50.4
set firewall name WAN-to-DMZ rule 30 destination port 50120
set firewall name WAN-to-DMZ rule 30 protocol udp
commit 
save
```