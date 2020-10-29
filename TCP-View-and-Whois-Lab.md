
# Part 1: TCP View
TCP View allows you to look at the TCP and UDP connections or streams that have been run on your system. It also allows you to look at the process name and ID associated with the connection on your end. The application is different from Wireshark because it shows more low-level information such as which process is using the open socket. That is very, very valuable information. For every open port and process on your computer, you want to know the process that has it open and the path to the process (where the executable exists on the disk).
Preparation
1. Download TCP View from the Sysinternals website
2. Run TCP-View with administrative rights and answer these questions and post your results to your GitHub page for this lab.


**SUBMISSION:** Find the connection which has sent the most bytes and identify the following:


**Process Name**
<pre>chrome.exe</pre>
**Path to where the executable exists (include the path and explain what tools were used to find it)**
<pre>C:\Program Files\Google\Chrome\pplication\chrome.exe

 I Used process properties in TCP view to find this</pre>
**Process ID**
<pre>11408</pre>
**Protocol**
<pre>UDP</pre>
**Remote Address**
<pre>172.253.63.188</pre>
**Remote Port**
<pre>5288</pre>
**Approximate Bytes Sent**
<pre>1,076,006</pre>
**Approximate Bytes received**
<pre>271,565</pre>


# Part 2: WhoIs
Preparation
Download Whois from the Sysinternals website
WhoIs is a mature Internet program (typically Unix) that uses the DNS to lookup information about a domain name.

1. Open cmd.exe as an administrator and run whois64 champlain.edu.


**SUBMISSION:** Find the following in your Champlain whois query:

**Name of Administrative Contact**
<pre>Chris North</pre>
**Email of Administrative Contact**
<pre>cnorth@champlain.edu</pre>
**Name of Technical Contact**
<pre>Wayne Buttles</pre>
**Phone number of Technical Contact**
<pre>+1.8028602710</pre>
**Primary Name Server**
<pre>NS.CHAMPLAIN.EDU</pre>
**When the Domain Name expires**
<pre>31-Jul-2021</pre>


***


**SUBMISSION:** Run whois on a site you frequently use. Submit the same information as above.

**Note:** The site I used was www.vmware.com

**Name of Administrative Contact**
<pre>Host Master</pre>
**Email of Administrative Contact**
<pre>domains@vmware.com</pre>
**Name of Technical Contact**
<pre>Host Master</pre>
**Phone number of Technical Contact**
<pre>+1.8774869273</pre>
**Primary Name Server**
<pre>dns1.p05.nsone.net</pre>
**When the Domain Name expires**
<pre>N/A
This wasn't displayed in the command window</pre>





