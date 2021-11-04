## Brief Summary
In this lab, I set up a file server and created shared drives among users in the domain. I created a public drive that is shared among all domain users, and a home drive for each user on the domain.

## How I Set up a File Server 
* First off, I had to set the network interface configuration of the file server:
* I used the ```netsh``` command to do this.
  * I set the ip address using the following syntax ```netsh interface ipv4 set address name="YOUR INTERFACE NAME" static IP_ADDRESS SUBNET_MASK GATEWAY```
  * I set the ip address using the following syntax ```netsh interface ipv4 set dns name="YOUR INTERFACE NAME" static DNS_SERVER```
* Using Server Manager on another computer, add the File Server to the servers to manage, then using "Add Roles and Features", add the File  Server Role and the File Server Resource Manager feature
* Then I created a folder in the C:\ directory called "Shares" on the file server which would be the location where the shared directories are stored
* Using Server manager, in the "Shares" section of "File and Storage Devices", I created two different shares. One was called Public$, and the other was called Home$
  * For the Home$ folder, I set a quota of 2GB for each user it is assigned to.


