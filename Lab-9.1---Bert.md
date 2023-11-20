This lab involves the steps to creating a vulnerable system using the Bert.exe and Bert.dll software. This lab was performed on a Windows 10 Virtual machine on an isolated network. A kali linux machine was also used as the attacker system.

## Bert.exe Basic Information
1. On the Windows device, run the bert.exe application. Make sure the .exe and .dll file are in the same location before running  the application.
2. On the Windows device, with Bert.exe running, run the command ```netstat -aon``` in PowerShell to show listening ports on the system. This reveals that the Bert service is running on port 8777.
3. This can be confirmed by running an nmap scan from the kali device against port 8777 of the Windows device.<br>

![image](https://github.com/Zacham17/my-tech-journal/assets/70924115/18651439-3ffc-4d3f-8bae-d77c3c8af5f1)
<br>

4. A connection can be made to the bert service using the nc command from the kali device. The command syntax is ```nc -nv WINDOWS_IP 8777```. From here simple commands can be run to input values. The BERT command being used is shown below.<br>

![image](https://github.com/Zacham17/my-tech-journal/assets/70924115/81c005d0-9891-4eda-851a-4c6f25f5a243)
<br>

# Buffer Overflow of Bert
### The Initial Fuzzing
