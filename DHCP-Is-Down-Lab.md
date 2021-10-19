## Brief Summary
In this lab, I setup the DHCP Server function on AD02 using remote server manager.

## How To Set up DHCP on Windows
Here are steps for how to set up the DHCP service on a windows server:
* In Server Manager, select "Add Roles or Features"
* Select the DHCP role and click next until you have installed DHCP.
* There will be a notification to configure DHCP on the main server manager page. Click it to start DHCP configuration.
* Here you will authorize the DHCP server.
* You can configure more DHCP settings by clicking Tools > DHCP
* A scope can be configured by right clicking on IPv4 and clicking New Scope
  * A scope defines what IP addresses the DHCP server will lease out
* In the scope options, you can also set the Default gateway and DNS Servers for the DCHP server to give hosts as well.

## How I Set Up DHCP on AD02
To set up DHCP on my AD02 Server, I followed the steps that I defined above. Here are some specifics:
* I used remote server manager from a workstation VM to set up DHCP on AD02. To do this, I had to first set a static IP on my workstation
* I set the scope of the DHCP server to use addresses ending in 150 to 175
* I set the router and DNS addresses according to my network.