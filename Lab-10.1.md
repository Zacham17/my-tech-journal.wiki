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
- I changed the ownership of the effective_user file

