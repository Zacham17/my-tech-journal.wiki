# Activity 3.1: DNS Enumeration

## Port Scanner Script 
* I wrote a script that uses the timeout command to check for an open port on all hosts in a /24 network.
* The code for my script can be found [here](https://github.com/Zacham17/SEC335_EthicalHacking/blob/main/week03/portscanner2.sh)

## DNS Reverse Lookup
* I did a reverse DNS lookup using the command ```nslookup 10.0.5.21 10.0.5.22```
* I wrote a script that performs a reverse DNS lookup on all hosts on a network, when given the DNS server to use, and returns all resolvable hosts with their name
* The code for the script can be found [here](https://github.com/Zacham17/SEC335_EthicalHacking/blob/main/week03/dns-resolver.sh)

## Using Nmap to find DNS servers
* I used the command ```sudo nmap -Pn -p 53 10.0.5.0/24 --open -oG dns-servers2.txt```
* That command checks port 53 on all hosts in the 10.0.5.0/24 network, only outputs the hosts with port 53 open, and then puts it in a greppable form and outputs into dns-servers2.txt
* I wrote a short script, that can be found [here](https://github.com/Zacham17/SEC335_EthicalHacking/blob/main/week03/GrepNmap.sh), to parse the dns-servers2.txt file into the desirable output

## Reverse lookup with nmap
* I used nmap to do a reverse lookup on the 10.0.5.0/24 network using the command ```sudo nmap -sL 10.0.5.0/24 --dns-servers 10.0.5.22 | grep "shire" | cut -b 22-```
* This command uses grep to choose the appropriate lines to output. It also uses the cut command to only show the desired information

## Zone Transfer
* I used the command ```dig @8.8.8.8 +short NS zonetransfer.me``` to find the name servers
  * The output returned "nsztm1.digi.ninja" and "nsztm2.digi.ninja"
* I then used the commands ```dig axfr @nsztm1.digi.ninja zonetransfer.me > zt.txt``` and ```dig axfr @nsztm2.digi.ninja zonetransfer.me >> zt.txt``` to attempt the zone transfers and output the results to the zt.txt file
* I then used the series of commands ```cat zt.txt | grep -E '[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}' | awk {'print $1","$5'} | grep -v ";"``` to parse the zt.txt file to only show the hostname and associated IP address

## Notes
* [[DNS Resolution and Enumeration Notes]]
* [[Nmap Notes]]

## Reflection
In this lab I learned a lot about the various ways to gather information related to DNS. I also have improved my skills in scripting. I am learning more about ways to parse information using scripts, with the help of online resources.

## Resources
* https://www.putorius.net/grep-an-ip-address-from-a-file.html#:~:text=In%20Linux%20you%20can%20use,as%20a%20extended%20regular%20expression
* https://www.geeksforgeeks.org/cut-command-linux-examples/
* https://nmap.org/book/host-discovery-dns.html

