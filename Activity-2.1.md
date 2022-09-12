# Activity 2.1 Host Discovery

## Writing a Ping Bash Script
- I wrote a script that pings IP addresses in a certain range and outputs the addresses that respond
- The code I wrote can be found [here](https://github.com/Zacham17/SEC335_EthicalHacking/blob/main/week02/ping_all.sh)
- After running the file, the output is put into a file called sweep.txt
- I also decided to use the ```$(date)``` variable to show the date and time the ping was done

## Writing an FPing Bash Script
- I wrote a bash script that uses the fping command to reach a range of ip addresses
- The code that I wrote can be found [here](https://github.com/Zacham17/SEC335_EthicalHacking/blob/main/week02/fping_all.sh)
- The grep command was used to only output the "alive" IP addresses into the output file
- After running the file, the output is put into a file called sweep2.txt

## Running Nmap scans
- Nmap is a tool that can be used to scan IP addresses for open ports, and more.
- Nmap should be run using ```sudo``` to provide the most results
- I wrote a bash script that scans a range of IP addresses using the ```nmap -sn``` command
- The code that I wrote can be found [here](https://github.com/Zacham17/SEC335_EthicalHacking/blob/main/week02/nmap_all.sh)
- The purpose of the scan is to find available hosts using an nmap scan. The available hosts are then output to the sweep3.txt file


## Lab Reflection
- I am not very familiar with bash scripting, so I did have some difficulty determining how to isolate the reachable IP addresses and outputting them into a file at first, but after some research, I was able to do it using a combination of conditional statements, ```2>/dev/null``` and ```[ $? -eq 0]````

## References used
- I used the following references to assist me in writing my scripts for the lab
  - https://stackoverflow.com/questions/7101995/what-does-if-eq-0-mean-for-shell-scripts#:~:text=%24%3F%20is%20the%20exit%20status,and%201%20if%20not%20found.


  - https://linuxhint.com/two-dev-null-command-purpose/#:~:text=After%20executing%20the%20ping%20command,of%20the%20command%20is%20discarded.
