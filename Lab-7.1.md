# Lab 7.1 : Exploiting Pippin

## Active Recon on Pippin Host
- The IP address of the Pippin host is 10.0.5.25
- A command that I used for recon on the pippin host was ```sudo nmap -A -sV -O -p 1-6000 10.0.5.25```
- The command revealed that the FTP is running on port 21, SSH on port 22 and HTTP on port 80. 
- The command also revealed that the FTP server allowed anonymous login and some files and directories that are accessible to the anonymous user
- I also also