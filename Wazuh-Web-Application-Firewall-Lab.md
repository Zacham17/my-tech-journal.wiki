# Temporary fw01 Firewall Rule
- On fw01 I needed to create a firewall rule that allowed web01 to receive updates and download modSecurity.
- For the WAN-to-DMZ firewall, I allowed established connections using the following commands:
```
set firewall name WAN-to-DMZ rule 1 action accept
set firewall name WAN-to-DMZ rule 1 state established enable
commit
save
```  
- For the DMZ-to-WAN firewall, I created a rule that allowed connections to the WAN from web01 in order for it to download updates and software. I used the following commands to do so:
```
set firewall name DMZ-to-WAN rule 999 action accept
set firewall name DMZ-to-WAN rule 999 action description "Updates to web01"
set firewall name DMZ-to-WAN rule 999 source address 172.16.50.3
commit
save
```

# mod_security on web01
- On web01, I installed mod_security, the core ruleset associated with it, and the php to make the webshell work, all using the the following command: 
  - ```sudo yum install mod_security mod_security_crs php php-common php-opcache php-cli php-gd php-curl php-mysqlnd -y```
  - Note: In order for the command to work, rule 999 on the DMZ-to-WAN firewall must be enabled and active
- After the command executed, I deleted rule 999 on the DMZ-to-WAN firewall