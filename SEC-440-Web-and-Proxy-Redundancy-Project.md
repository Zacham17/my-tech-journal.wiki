In this project, I completed the following objectives:
- Configured and Networked the following systems:
  - ha01(Load Balancing system)
  - ha02(Load Balancing System)
  - web02
- Configured redundant Load Balancing and Web Servers
- Configured port forwarding for the following:
  - HTTP(port 80) from the WAN to port 8080 on the load balancers on the OPT network
  - NAT from the OPT network to the WAN network
- Set redundant default gateway on OPT systems

The next portion of this page will cover each system and the setup and configuration involved for this project.

# vyos1 Updated Configuration
This sections will outline additional changes made to the vyos1 system since Project 1.

### Network Information:
- Eth0(WAN) IP : 10.0.17.24
- Eth1(LAN) IP : 10.0.5.2
- Eth2(OPT) IP : 10.0.6.2
- Virtual IP(LAN) : 10.0.5.1
- Virtual IP(WAN) : 10.0.17.114
- Virtual IP(OPT) : 10.0.6.1
- Default Gateway : 10.0.17.2
- Name Server: 10.0.17.2

### Network Configuration Commands:
The following commands were used for vyos1's network configuration for the newly added OPT network:
```
set interfaces ethernet eth2 address '10.0.6.2/24'
set interfaces ethernet eth2 description 'OPT'
set service dns forwarding allow-from '10.0.6.0/24'
set service dns forwarding listen-address '10.0.6.1'
set service dns forwarding listen-address '10.0.6.2'
```

### Port Forwarding

The commands below are used to port forward from the LAN to the WAN. This allows internet connection from the LAN network.
```
set nat source rule 20 description 'NAT from OPT to WAN'
set nat source rule 20 outbound-interface 'eth0'
set nat source rule 20 source address '10.0.6.0/24'
set nat source rule 20 translation address 'masquerade'
```

In this project, HTTP traffic will now be forwarded to the Load Balancers and then the web servers rather than directly to the web servers.

The nat rule that forwards http traffic directly to port 80 on web01 can be removed. This is done using the command, ```del nat destination rule 10```

The commands below are used to port forward connection on port 80 from the WAN to the load balancers on the OPT network.
```
set nat destination rule 30 description 'HTTP->Load Balancers'
set nat destination rule 30 destination port '80'
set nat destination rule 30 inbound-interface 'eth0'
set nat destination rule 30 protocol 'tcp'
set nat destination rule 30 translation address '10.0.6.10'
set nat destination rule 30 translation port '8080'
```

### Virtual Router Redundancy Protocol(VRRP)
VRRP is used to create redundancy between vyos1 and vyos2. It allows for multiple devices to share a virtual IP address. This creates an environment where if one device goes down, the other device will still supply services to connected devices. The commands below were used to configure VRRP for the OPT network:
```
set high-availability vrrp group optgroup address 10.0.6.1/24
set high-availability vrrp group optgroup interface 'eth2'
set high-availability vrrp group optgroup priority '200'
set high-availability vrrp group optgroup vrid '20'
```

This is where the virtual IP addresses are set. The priority specifies which devices are prioritized when being connected to by other devices. The higher the number, the higher the priority. Vyos1 is the master in this scenario.

# vyos2 Updated Configuration
Network Information:
- Eth0(WAN) IP : 10.0.17.84
- Eth1(LAN) IP : 10.0.5.3
- Eth2(OPT) IP : 10.0.6.3
- Virtual IP(LAN): 10.0.5.1
- Virtual IP(WAN): 10.0.17.114
- Virtual IP(WAN): 10.0.6.1
- Default Gateway: 10.0.17.2
- Name Server: 10.0.17.2

### Network Configuration Commands:
The following commands were used for vyos2's network configuration for the newly added OPT network:
```
set interfaces ethernet eth2 address '10.0.6.3/24'
set interfaces ethernet eth2 description 'OPT'
set service dns forwarding allow-from '10.0.6.0/24'
set service dns forwarding listen-address '10.0.6.1'
set service dns forwarding listen-address '10.0.6.2'
```

### Port Forwarding

The commands below are used to port forward from the LAN to the WAN. This allows internet connection from the LAN network.
```
set nat source rule 20 description 'NAT from OPT to WAN'
set nat source rule 20 outbound-interface 'eth0'
set nat source rule 20 source address '10.0.6.0/24'
set nat source rule 20 translation address 'masquerade'
```

In this project, HTTP traffic will now be forwarded to the Load Balancers and then the web servers rather than directly to the web servers.

The nat rule that forwards http traffic directly to port 80 on web01 can be removed. This is done using the command, ```del nat destination rule 10```

The commands below are used to port forward connection on port 80 from the WAN to port 8080 on the load balancers on the OPT network.
```
set nat destination rule 30 description 'HTTP->Load Balancers'
set nat destination rule 30 destination port '80'
set nat destination rule 30 inbound-interface 'eth0'
set nat destination rule 30 protocol 'tcp'
set nat destination rule 30 translation address '10.0.6.10'
set nat destination rule 30 translation port '8080'
```

### Virtual Router Redundancy Protocol(VRRP)
VRRP is used to create redundancy between vyos1 and vyos2. It allows for multiple devices to share a virtual IP address. This creates an environment where if one device goes down, the other device will still supply services to connected devices. The commands below were used to configure VRRP for the OPT network:
```
set high-availability vrrp group optgroup address 10.0.6.1/24
set high-availability vrrp group optgroup interface 'eth2'
set high-availability vrrp group optgroup priority '100'
set high-availability vrrp group optgroup vrid '20'
```

This is where the virtual IP addresses are set. The priority specifies which devices are prioritized when being connected to by other devices. The higher the number, the higher the priority. Vyos2 is the backup in this scenario.

## All Vyos configuration commands:
The links below lead to files containing the configuration commands for vyos1 and vyos2
- [Vyos1 Week 4 Config](https://github.com/Zacham17/my-tech-journal/blob/master/SEC440/vyos01_week4_config.txt)
- [Vyos2 Week 4 Config](https://github.com/Zacham17/my-tech-journal/blob/master/SEC440/vyos02_week4_config.txt)

NOTE: The following command can be used to show the configuration commands that have been used on a vyos machine:
```
show configuration commands | grep -v "syslog global\|ntp\|login\|console\|config\|hw-id\|loopback\|conntrack"
```

# web02

### Network Information:
- IP : 10.0.5.100
- Default Gateway: 10.0.5.1
- Name Server: 10.0.5.1

The network information was configured using the nmtui tool. As seen, the default gateway was set to the virtual IP address created with VRRP.

### HTTPD Setup
I installed apache web server onto web01.

I ran the commands below:
```
sudo yum update httpd
sudo yum install httpd

sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --permanent --add-service=https
sudo firewall-cmd --reload
```

In the /var/www/html/ directory, I added an index.html file with arbitrary code to identify web02.
I then started the httpd service by running the command ```sudo systemctl start httpd```

# ha01(Master Load Balancer)
The ha01 system is a load balancer that uses HAProxy to balance connections between web01 and web02. There are two HAProxy load balancers in this lab, so the keepalived service is used to establish redundancy between the two.

### Network Information:
- IP : 10.0.6.11/24
- Virtual IP(Used for VRRP): 10.0.6.10
- Default Gateway: 10.0.6.1
- Name Server: 10.0.6.1

Netplan is used for initial network configuration. The /etc/netplan/00-installer-config.yaml file was configured as shown below:
![image](https://github.com/Zacham17/my-tech-journal/assets/70924115/01033a0e-d3a3-40c0-934a-000c9c9feb19)

The command, ```sudo netplan apply``` was used to apply the configuration

## HAProxy Installation and Configuration
The following steps were used to install and configure HAProxy on ha01.

1. Run ```sudo apt update```
2. Install haproxy using ```sudo apt install haproxy```
3. Edit the /etc/haproxy/haproxy.cfg file by adding the following lines to the end of the file:
```
Frontend ha01
        bind 10.0.6.10:8080                                   
        default_backend webapps
        option forwardfor

backend webapps
        balance roundrobin
        server  web01   10.0.5.100:80 check
        server  web02   10.0.5.101:80 check
```
4. The syntax of the configuration can be checked using ```haproxy -f /etc/haproxy/haproxy.cfg -c -V```

Note: With this configuration, HAProxy can't be successfully run until keepalived is also installed and configured, since it is using the virtual IP that will be configured with keepalived.

## Keepalived Installation and Configuration
Keepalived is used to establish redundancy between ha01 and ha02 load balancers in this project. The following steps were taken to install and configure keepalived on ha01.

1. Run the command ```sudo apt install keepalived``` to install the service
2. Run the command ```sudo sed -i 's/#net.ipv4.ip_forward=1/net.ipv4.ip_forward=1/' /etc/sysctl.conf``` to allow for ip address forwarding
3. As the root user, run the command echo "net.ipv4.ip_nonlocal_bind = 1" >> /etc/sysctl.conf``` to allow the interface to be bound to keepalived.
4. Create and edit the /etc/keepalived/keepalived.conf file. The configuration used can be found [here](https://github.com/Zacham17/my-tech-journal/blob/master/SEC440/ha01_keepalived_config_week4.txt). This configuration sets the virtual IP address to 10.0.6.10, identifies peer devices, and sets the priority of the system. ha01 is the master system.
5. Run the command ```sudo systemctl start keepalived``` to start the service, and ```sudo systemctl enable keepalived``` to start the service on boot.

The HAProxy service can also be started/restarted now using the command ```sudo systemctl start haproxy``` or ```sudo systemctl restart haproxy```. 

# ha02(Backup Load Balancer)
The ha02 system is a load balancer that uses HAProxy to balance connections between web01 and web02. There are two HAProxy load balancers in this lab, so the keepalived service is used to establish redundancy between the two.

### Network Information:
- IP : 10.0.6.12/24
- Virtual IP(Used for VRRP): 10.0.6.10
- Default Gateway: 10.0.6.1
- Name Server: 10.0.6.1

Netplan is used for initial network configuration. The /etc/netplan/00-installer-config.yaml file was configured as shown below:
![image](https://github.com/Zacham17/my-tech-journal/assets/70924115/e7e8bc76-8b86-41d3-a233-dbc76f5b0e5c)

The command, ```sudo netplan apply``` was used to apply the configuration

## HAProxy Installation and Configuration
The following steps were used to install and configure HAProxy on ha02.

1. Run ```sudo apt update```
2. Install haproxy using ```sudo apt install haproxy```
3. Edit the /etc/haproxy/haproxy.cfg file by adding the following lines to the end of the file:
```
Frontend ha02
        bind 10.0.6.10:8080                                   
        default_backend webapps
        option forwardfor

backend webapps
        balance roundrobin
        server  web01   10.0.5.100:80 check
        server  web02   10.0.5.101:80 check
```
4. The syntax of the configuration can be checked using ```haproxy -f /etc/haproxy/haproxy.cfg -c -V```

Note: With this configuration, HAProxy can't be successfully run until keepalived is also installed and configured, since it is using the virtual IP that will be configured with keepalived.

## Keepalived Installation and Configuration
Keepalived is used to establish redundancy between ha01 and ha02 load balancers in this project. The following steps were taken to install and configure keepalived on ha02.

1. Run the command ```sudo apt install keepalived``` to install the service
2. Run the command ```sudo sed -i 's/#net.ipv4.ip_forward=1/net.ipv4.ip_forward=1/' /etc/sysctl.conf``` to allow for ip address forwarding
3. As the root user, run the command echo "net.ipv4.ip_nonlocal_bind = 1" >> /etc/sysctl.conf``` to allow the interface to be bound to keepalived.
4. Create and edit the /etc/keepalived/keepalived.conf file. The configuration used can be found [here](https://github.com/Zacham17/my-tech-journal/blob/master/SEC440/ha02_keepalived_config_week4.txt). This configuration sets the virtual IP address to 10.0.6.10, identifies peer devices, and sets the priority of the system. ha02 is the backup system.
5. Run the command ```sudo systemctl start keepalived``` to start the service, and ```sudo systemctl enable keepalived``` to start the service on boot.

The HAProxy service can also be started/restarted now using the command ```sudo systemctl start haproxy``` or ```sudo systemctl restart haproxy```. 

Redundancy between the load balancers is now establish and both HA01 and HA02 will balance the connections between web01 and web02.

# Requirement Testing
To test that I met the objectives of this project, I performed the following actions:

### Testing HTTP from WAN to web01
From xubuntu-wan, I used the curl command to check http connectivity.
- Running ```curl http://10.0.17.24``` should be successful in reaching web01 as vyos01 is the primary router
- Running ```curl http://10.0.17.84``` should be fail in reaching web01 as vyos02 is the backup and isn't used while vyos01 is active.
- Running ```curl http://10.0.17.114``` should be successful in reaching web01 as that is the virtual IP being used by both vyos1 and vyos2.

### Demonstrate virtual IP address usage
From xubuntu-wan, I run the command ```arp -a``` to show that the WAN interface on vyos1 is using its own IP address and the virtual IP.

### Testing Multi-Factor SSH from WAN to web01
From xubuntu-wan, I used the SSH command, ```ssh zachary@10.0.17.114```. The address in the command is the VRRP address. Executing this command established a connection to web01, and required the entry of a password and verification code to log in.

### Determining Active Firewall From LAN
Using the command, ```tracepath 10.0.17.2```, will reveal the active firewall. The ```arp -a``` command can also be used to show that the LAN interfaces on vyos1 and 2 are using its own IP address and the virtual IP is sharing a MAC with the active router.

### Confirming VRRP Redundancy
I disconnected vyos1 from all connected networks, and ran all of the above tests again. The tracepath command run from the lan-xubuntu system, now shows vyos2 as the active router.


# Reflection
I found this lab fairly simple, since it mostly refers back to a previous course I took. New thing that I learned how to do include configuring VRRP and Two Factor Authentication over SSH. Setting up VRRP was interesting to do and I think it will become useful in the future. I think redundancy is important in systems just in case something breaks. Something I had to remember for this lab is that when navigating to web01 from the WAN, the address to contact is the WAN address for the router(whether that be vyos1, vyos2, or the vrrp ip).

### References:
The following links lead to references used to complete this project:
- [Vyos](https://docs.vyos.io/en/equuleus/configuration/highavailability/index.html#:~:text=VRRP%20)
- [Digital Ocean](https://www.digitalocean.com/community/tutorials/how-to-set-up-multi-factor-authentication-for-ssh-on-centos-7)