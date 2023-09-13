In this project, I completed the following objectives:
- Configured and Networked the following systems:
  - vyos1
  - vyos2
  - xubuntu-wan
  - xubuntu-lan
  - web01
- Configured redundant WAN and LAN on vyos1 and vyos2
- Configured port forwarding for the following:
  - HTTP(port 80) from the WAN to web01 on the LAN
  - SSH(port 22) from the WAN to web01 on the LAN
    - MFA SSH to web01
    - Root SSH Disabled on web01
- Set redundant default gateway on LAN systems

The next portion of this page will cover each system and the setup and configuration involved for this project.

## vyos1

### Network Information:
- Eth0(WAN) IP : 10.0.17.24
- Eth1(LAN) IP : 10.0.5.2
- Virtual IP(LAN): 10.0.5.1
- Virtual IP(WAN): 10.0.17.114
- Default Gateway: 10.0.17.2
- Name Server: 10.0.17.2

### Network Configuration Commands:
The following commands were used for vyos1's network configuration(Virtual IPs are from VRRP Setup):
```
set interfaces ethernet eth0 address '10.0.17.24/24'
set interfaces ethernet eth0 description 'WAN'
set interfaces ethernet eth1 address '10.0.5.2/24'
set interfaces ethernet eth1 description 'LAN'
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
set service dns forwarding allow-from '10.0.5.0/24'
set service dns forwarding listen-address '10.0.5.2'
set service dns forwarding system
set service ssh listen-address '0.0.0.0'
set system host-name 'vyos01-zachary'
set system name-server '10.0.17.2'

```


### Virtual Router Redundancy Protocol(VRRP)


## vyos2
Network Information:
- Eth0(WAN) IP : 10.0.17.84
- Eth1(LAN) IP : 10.0.5.3
- Virtual IP(LAN): 10.0.5.1
- Virtual IP(WAN): 10.0.17.114
- Default Gateway: 10.0.17.2
- Name Server: 10.0.17.2


## All Vyos configuration commands:
The links below lead to files containing the configuration commands for vyos1 and vyos2
- [Vyos1 Config](https://github.com/Zacham17/my-tech-journal/blob/master/SEC440/vyos01_week3_config.txt)
- [Vyos2 Config](https://github.com/Zacham17/my-tech-journal/blob/master/SEC440/vyos02_week3_config.txt)

## xubuntu-wan

Network Information:
- IP : 10.0.17.54
- Default Gateway: 10.0.17.2
- Name Server: 10.0.17.2

## xubuntu-lan

Network Information:
- IP : 10.0.5.6
- Default Gateway: 10.0.5.1
- Name Server: 10.0.5.1

## web01

Network Information:
- IP : 10.0.5.100
- Default Gateway: 10.0.5.1
- Name Server: 10.0.5.1


Command Used to show configuration commands on vyos:
```show configuration commands | grep -v "syslog global\|ntp\|login\|console\|config\|hw-id\|loopback\|conntrack"```

## Requirement Testing