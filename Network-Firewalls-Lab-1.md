# Firewall Configuration
# On fw01
## Firewall Zone Creation
- On fw01, I created firewall zones and linked them to their respective interfaces using the following commands:
```
set zone-policy zone WAN interface eth0
set zone-policy zone DMZ interface eth1
set zone-policy zone LAN interface eth2
commit
save
```
## WAN and DMZ
- I then created firewalls for the WAN and DMZ and set them to have a default drop directive and I enabled violation logging for the firewalls using the following commands:
```
set firewall name WAN-to-DMZ default-action drop
set firewall name DMZ-to-WAN default-action drop
set firewall name WAN-to-DMZ enable-default-log 
set firewall name DMZ-to-WAN enable-default-log
```
- I then assigned the firewalls to their respective zones using the following commands:
```
set zone-policy zone WAN from DMZ firewall name DMZ-to-WAN 
set zone-policy zone DMZ from WAN firewall name WAN-to-DMZ 
commit
save
```
### Firewall Rules
- At this point, connections to web01 from rw01 will still fail because traffic rules are not set yet.
- I set a firewall rule on the WAN-to-DMZ firewall to allow http connections from the WAN to web01, using the following commands:
```
set firewall name WAN-to-DMZ rule 10 action 'accept'
set firewall name WAN-to-DMZ rule 10 description 'Allow HTTP from WAN to DMZ'
set firewall name WAN-to-DMZ rule 10 destination address '172.16.50.3'
set firewall name WAN-to-DMZ rule 10 destination port '80'
set firewall name WAN-to-DMZ rule 10 protocol 'tcp'
commit
save
```
- At this point, a connection from rw01 on the WAN still fails because the connection is only allowed one way.
- To fix this, I added a firewall rule to the DMZ-to-WAN firewall that allows established connections back through the firewall using the following commands:
```
set firewall name DMZ-to-WAN rule 1 action 'accept'
set firewall name DMZ-to-WAN rule 1 state established 'enable'
commit
save
```
- After this, I was able to browse to web01.
- I followed similar steps to configure firewall rules for the other firewalls

## LAN and DMZ
- I then created firewalls for the LAN and DMZ and set them to have a default drop directive and I enabled violation logging for the firewalls using the following commands:
```
set firewall name LAN-to-DMZ default-action drop
set firewall name DMZ-to-LAN default-action drop
set firewall name LAN-to-DMZ enable-default-log 
set firewall name DMZ-to-LAN enable-default-log
```
- I then assigned the firewalls to their respective zones using the following commands:
```
set zone-policy zone LAN from DMZ firewall name DMZ-to-LAN 
set zone-policy zone DMZ from LAN firewall name LAN-to-DMZ 
commit
save
```
### Firewall Rules
- I set a firewall rule on the LAN-to-DMZ firewall to allow http connections from the WAN to web01, using the following commands:
  - Rule 20 to allow http connections
```
set firewall name LAN-to-DMZ rule 20 action 'accept'
set firewall name LAN-to-DMZ rule 20 description 'LAN to web01'
set firewall name LAN-to-DMZ rule 20 destination address '172.16.50.3'
set firewall name LAN-to-DMZ rule 20 destination port '80'
set firewall name LAN-to-DMZ rule 20 protocol 'tcp'
commit
save
```
  - Rule 30 to allow SSH connections
```
set firewall name LAN-to-DMZ rule 30 action 'accept'
set firewall name LAN-to-DMZ rule 30 description 'mgmt01 to DMZ'
set firewall name LAN-to-DMZ rule 30 destination address '172.16.50.3'
set firewall name LAN-to-DMZ rule 30 destination port '22'
set firewall name LAN-to-DMZ rule 30 protocol 'tcp'
commit
save
```
- I added a firewall rule to the DMZ-to-LAN firewall that allows established traffic back through the firewall using the following commands:
```
set firewall name DMZ-to-LAN rule 1 action 'accept'
set firewall name DMZ-to-LAN rule 1 state established 'enable'
commit
save
```
- After this, I was able to browse to web01.
- I followed similar steps to configure firewall rules for the other firewalls


# Firewall Rule creation
# Debugging Firewall Blocks
# Exporting vyos configurations
