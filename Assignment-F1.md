# Assignment F1 : Home Pentesting Lab

This lab involves the creation of a pentesting environment. This lab was completed in four milestones and this page will follow the setup of the environment and tests ran to ensure its functionality. All of the VMs in this lab were set up using VMWare.



# Milestone 1: VMWare and Kali

## Configuring NAT(VMNet 8), VMNet 4, VMNet 5, and VMNet 6:
- In the Virtual Network Editor of VMWare, I edited VMNet8 to have the IP address: 192.168.229.0, and made sure it was set to NAT
- I then created VMNet 4, 5, and 6, all set as Host-Only Networks. I also unchecked the use of local DHCP and connecting a host virtual adapter
  - I set the address for VMNET4 to 10.0.4.0, VMNET5 to 10.0.5.0, and VMNET6 to 10.0.6.0


## Kali Installation and Setup:
- I set up a kali Base VM in VMWare using a custom configuration install with the following specifications:
  - VMWare Name: kali-base
  - Hostname: kali
  - RAM: 4GB
  - Disk Size: 40GB
  - Network: NAT(VMNet8)
- I used an ISO image file for the kali installation
- I powered on the Virtual Machine and completed the kali Installation with default settings except:
  - Set user as "deployer", with a password of my choice
- After the Installation Finished, at the reboot screen, I shut down the VM.
- I then Cloned the VM and called it kali-lab, which is the VM that will be used for this assignment
- I then started the kali-lab VM and made sure that I had a successful internet connection by pinging google.com. I did get a reply, telling me that I have an internet connection.

# Milestone 2: Vyos

## Vyos Installation and Setup:
- I set up a vyos Base VM in VMWare using a custom configuration install with the following specifications(NOTE: Vyos is Debian Based):
 - VMWare Name: vyos-base
  - RAM: 1GB
  - Disk Size: 8GB
  - Network Adapter 1: NAT(VMNet8)
  - Network Adapter 2: NAT(VMNet8)
- I used an ISO image file for the vyos installation
- I booted up the vyos-base VM and ran the command ```install image``` to begin the installation
- I accepted all defaults and said "yes" to the installation.
- I then entered a password for the "vyos" user
- I then rebooted the system using the ```reboot``` command
- I logged into the system as the vyos user

### Vyos Network Configuration
- I used the command ```configure``` to enter configuration mode
- The command ```show interfaces``` can be used to display the network interfaces and their information
- I deleted the eth0 and eth1 interfaces using the commands ```delete interfaces ethernet eth0 hw-id```, and ```delete interfaces ethernet eth1 hw-id```
- I then used the ```commit``` command to apply the changes and ```save``` to save them.
- I then used the ```exit``` command to exit configuration mode
- I then shutdown using the ```poweroff``` command

## Snapshot and Clone of vyos-base
- I removed the CD-ROM from the VM
- I then took a snapshot of the vyos-base VM and called the snapshot Base.
- Then I created a linked clone of the Base snapshot and named it vyos-lab.

## Vyos Network Configuration
- I powered on the vyos-lab VM and logged in as the "vyos" user.
- Then in VMWare change the second network adapter of vyos-lab to use VMNet5
- I then configured eth0 and eth1 on vyos using the following commmands:
```
configure
set interfaces ethernet eth0 address '192.168.229.10/24'
set interfaces ethernet eth0 description 'Nat on VMware Host'
set interfaces ethernet eth1 address '10.0.5.2/24'
set interfaces ethernet eth1 description 'VMNET5-RANGE'
set protocols static route 0.0.0.0/0 next-hop 192.168.229.2
set service ssh listen-address '192.168.229.10'
set system name-server '192.168.229.2'
commit
save
```
  - Note: Each new line is the next command
- The above commands assign IP addresses and descriptions to eth0 and eth1 network adapters. It also specifies the "next-hop" which is essentially the gateway to be used. The ssh listen-address is also specified. The DNS server is specified too.
- I exited configuration mode and then made sure I had internet access by pinging google.com



## Milestone 3: The CentOS Target

## Milestone 4: VPN Connectivity to the Target Network