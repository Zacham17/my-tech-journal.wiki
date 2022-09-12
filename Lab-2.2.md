# Lab 2.2
## Testing Windows 10 VM and Kali VM Connectivity with Ping and Nmap
### Ping
- Using the ping command, I was able to ping my Kali VM from my windows 10 workstation, but was unable to successfully ping my Windows 10 VM from my Kali VM. This is because, by default, windows doesn't allow incoming ICMP connections/requests

### Nmap
- From my Kali VM, I ran wireshark, and ran the command ```sudo nmap -p 9999 10.0.17.140```, which resulted in some ARP packets showing in wireshark.

## Remote Desktop from Kali to Windows
- 
