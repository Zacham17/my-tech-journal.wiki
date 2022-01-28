# Summary

## Configuring SNMP on PfSense:
* On a browser, navigate to the PfSense firewall configuration page.
* Navigate to Services > SNMP
* To set up SNMP, I checked the box to enable SNMP, Bound SNMP to the LAN interface and use my name for the System Contact. I also set a community string
* After configuration, restart SNMP using the restart button

## Disabling Root SSH access:
* On a system with SSH installed, enter the command ```sudo vim /etc/ssh/sshd_config```
* Find the line in the file that reads "#PermitRootLogin yes", and change it to "PermitRootLogin no"
  * Make sure to remove the "#" to uncomment the line
* Save the file
* Restart ssh with ```sudo systemctl restart sshd.conf```

## Installing SNMP Client
* Install SNMP client with the command ```sudo yum install net-snmp-utils```
* The ```snmpwalk``` command can be used to gather SNMP values. 
  * The exact command I used was ```snmpwalk -Os -c SYS265 -v2c fw01-morris system```, where SYS265 is the community string and fw01-morris is the system that is being queried
