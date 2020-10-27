# Part 1: nslookup

1. Click on the magnifying glass in the Windows taskbar and type ‘cmd’. Open the Command Prompt application that pops up.
2. The command nslookup is used to find the IP address of a host and the hostname for an IP address.
3. Type into the command prompt window
   **nslookup champlain.edu**
The IP address shown in the ‘Non-authoritative answer’ portion is Champlain’s web server next to “Addresses”
Copy the output to your GitHub submission and put asterisks next to the IP Address(es).

<pre>
C:\Users\zachary.morris>nslookup champlain.edu
Server:  ns.champlain.edu
**Address:  216.93.145.253

Name:    champlain.edu
**Address:  208.115.107.132

</pre>

# Part 2: Ping
Type **ping x.x.x.x** into your command prompt, replacing x.x.x.x with the Champlain.edu IP address you found in Part 1. Let the program run to completion. Copy the output to your GitHub submission and put asterisks next to the IP Address(es).

<pre>
C:\Users\zachary.morris>ping 208.115.107.132

Pinging **208.115.107.132 with 32 bytes of data:
Reply from **208.115.107.132: bytes=32 time=164ms TTL=49
Reply from **208.115.107.132: bytes=32 time=156ms TTL=49
Reply from **208.115.107.132: bytes=32 time=125ms TTL=49
Reply from **208.115.107.132: bytes=32 time=147ms TTL=49

Ping statistics for **208.115.107.132:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 125ms, Maximum = 164ms, Average = 148ms

</pre>
