# rw01 Setup
### Network Adapter:
  - SEC350-WAN
- I set the hostname on the rw01 system to rw01-zachary
- I added a new sudo user to the system
- I adjusted the network configuration as follows:
### Network configuration:
- IP: 10.0.17.33
- Default Gateway: 10.0.17.2
- DNS: 10.0.17.2


# fw01 Setup
## Network Adapters:
  - SEC350-01-WAN
  - SEC350-01-DMZ-zachary.morris
  - SEC350-01-LAN-zachary.morris
- I set the hostname on the fw01 system to fw1-zachary
- I adjusted the network configuration as follows, while disabling DHCP:
## Network configuration:
- eth0 IP: 10.0.17.133/24 (WAN)
- eth1 IP: 172.16.50.2/29 (DMZ)
- eth2 IP: 172.16.50.2/24 (LAN)

## Internet Access
- I used the following commands, in configuration mode, to allow fw01 to reach the internet:
  - ```set protocols static route 0.0.0.0/0 next-hop 10.0.17.2```
  - ```set system name-server 10.0.17.2```

## web01 setup 