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

# Part 3: Tracert (Where in the world in Champlain’s web server?)
Now, type **tracert -d www.champlain.edu** in your command prompt. The switch -d will not resolve hostnames so it runs faster. Let the program run to completion, and copy the output into your GitHub lab submission.

<pre>
C:\Users\zachary.morris>tracert -d www.champlain.edu

Tracing route to www.champlain.edu [208.115.107.132]
over a maximum of 30 hops:

  1    49 ms   115 ms    98 ms  184.171.149.252
  2   111 ms   133 ms    91 ms  10.0.0.111
  3   129 ms   114 ms    94 ms  10.0.2.2
  4    24 ms     7 ms    13 ms  204.13.40.101
  5     7 ms    10 ms    10 ms  10.10.129.85
  6   108 ms    82 ms    44 ms  10.10.129.77
  7   125 ms   120 ms    82 ms  216.66.24.137
  8   102 ms   118 ms   101 ms  184.105.213.217
  9   341 ms   119 ms   177 ms  184.104.193.173
 10   136 ms   105 ms   157 ms  184.105.223.178
 11   171 ms   143 ms   186 ms  184.104.194.21
 12   148 ms   182 ms   173 ms  206.81.80.37
 13   119 ms   142 ms   140 ms  216.244.88.166
 14   166 ms   128 ms   117 ms  216.244.88.10
 15   164 ms   122 ms   169 ms  216.176.176.116
 16   196 ms   193 ms   147 ms  208.115.107.132

Trace complete.

</pre>

Tracert shows you the path your network traffic takes from your machine to champlain.edu. Analyze the path that tracert returned (take note of the names/IPs returned from each hop in the route!)

How many hops did it take to get to the web server hosting www.champlain.edu?
<pre>
It took 16 hops.
</pre>


