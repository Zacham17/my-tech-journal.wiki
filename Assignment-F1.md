# Assignment F1 : Home Pentesting Lab

This lab involves the creation of a pentesting environment. This lab was completed in four milestones and this page will follow the setup of the environment and tests ran to ensure its functionality. All of the VMs in this lab were set up using VMWare.



## Milestone 1: VMWare and Kali
### Configuring NAT(VMNet 8), VMNet 4, VMNet 5, and VMNet 6
- In the Virtual Network Editor of VMWare, I edited VMNet8 to have the IP address: 192.168.229.0, and made sure it was set to NAT
- I then created VMNet 4, 5, and 6, all set as Host-Only Networks. I also unchecked the use of local DHCP and connecting a host virtual adapter
  - I set the address for VMNET4 to 10.0.4.0, VMNET5 to 10.0.5.0, and VMNET6 to 10.0.6.0


### Kali Installation and Setup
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

## Milestone 2: Vyos


## Milestone 3: The CentOS Target

## Milestone 4: VPN Connectivity to the Target Network