# SEC335 Lab 10.1: Linux Permission Vulnerabilities

## Effective User Program
- I used the a program called effective_user.c, that can be found [here](https://github.com/Zacham17/SEC335_EthicalHacking/blob/main/week10/effective_user.c), to learn more about and experiment with.
- This file prints out the "effective user name" of the running process.
- I compiled the file using the command ```gcc effective_user.c -o effective_user```
- I then executed the file as a normal user (champuser), using ```./effective_user```. The ouput returned "champuser"
- I then ran the command, ```sudo ./effective_user```, which returned "root"

## Permissions Octals
- There are different octal numbers that specify the permissions of a file. They specify as follows:
  - 4 : r (read permission)
  - 2 : w (write permissions)
  - 1 : x (Execute permissions)
  - 0 : - (null)
- File permissions are split into permissions for users, groups, and other.
- An example permissions would look like ```-rwx-r-xr-x``` which could be shown as ```0755```
- Note: An ```s``` in the place of an ```x``` indicates a SUID executable file, which would be reflected by a ```4``` at the beginning of the octal
- A SUID executable allows a user to run the file with the same permissions as the owner of the file.
- An example of this is the /usr/bin/passwd file. The permissions of the /usr/bin/passwd file are ```-rws-r-xr-x``` or ```4755```

## Change File Ownership and Add SUID
- I changed the ownership of the effective_user file to root using the command ```sudo chown root:root effective_user```
- I then added the SUID bit using the command ```sudo chmod u+s effective_user```.
- Then I ran the command ```./effective_user``` as a normal user and the output was now "root"

## Searching for SUID programs
- I used the following [resource](https://docs.oracle.com/cd/E19683-01/816-4883/6mb2joatb/index.html) to learn how to search for SUID programs on kali.
- To find all SUID programs on my Kali VM, I used the command ```find / -perm /4000 -type f 2>/dev/null```
  - The ```2>/dev/null``` sends error messages to /dev/null
- In the output, I saw various files, including my effective_user file

## Finding SUID file on Rocky
- I used ssh to log into the rocky system.
- I had been told that the SUID program began with "b" so I then used the command ```find / -perm /4000 -type f 2>/dev/null | grep "/b"``` to find the SUID file
- The command output files in the /usr/bin/ directory, but I still found the file I was looking for, called "booger"

## RWX Errors
- On my kali VM, I made a file called world_write_test.txt in the /etc/ directory
- I then used the command, ```sudo chmod o+w /etc/world_write_test.txt``` to make the file world writeable. The "o" specifies other, which applies to any user.
- I then searched for and found the file I just created using the command, ```find /etc/ -perm -o=w -type 2>/dev/null```

## Finding World Writable File on Rocky
- Back on rocky, I was told a file starting with "s" that was world-writeable was on rocky. I had also been informed that the sys and proc directories would give false positives.
- Knowing the above, I used the command ```find / -perm /o=w -type f 2>/dev/null | grep "/s" | grep -v -e "^/sys" -e "^/proc"``` to find the file, which I discovered to be ```/usr/share/games/solitaire```


