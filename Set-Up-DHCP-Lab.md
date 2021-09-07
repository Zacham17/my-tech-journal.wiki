## Brief Summary
* In this lab, I set up the Linux Virtual Machine(called dhcp01) as a DHCP server. I then set up the workstation VM to use the DHCP server to get its IP addresses.
## Notes
* PuTTy was used in this lab to remotely connect the dhcp01
* DHCP was installed on dhcp01 using the command, ```sudo yum install dhcp```.
* I used the vi text editor to edit the DHCP configuration file, which has the filepath ```/etc/dhcp/dhcpd.conf```

## New Terms/Steps
* In this lab, the process of setting up a DHCP server on a linux based system was new to me, and I learned about the various processes you go about doing so. 
* I also learned about various commands in this lab and got a little more familiar with PuTTy than I already was. 
* Some new commands I used were:
  * ```firewall-cmd``` : I used this command in combination with various options such as ```--add-service=dhcp``` and ```--permanent``` to add DHCP services to the virtual machine.
  * ```systemctl``` : 


