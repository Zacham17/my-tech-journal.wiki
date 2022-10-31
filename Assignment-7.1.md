# Assignment 7.1: Webshells

## Preparation
- A script to exploit a backdoor is located at /usr/share/webshells/php/simple-backdoor.php
  - The script allows for command execution through a URL
- I made a directory called "webshell" and in it, I put an index.html file and I copied the simple-backdoor.php file into the directory
- I started running a PHP Web Server using the command ```php -S 127.0.0.1:8090 -t```
  - This command runs a web server that listens on port 8090


## Exploitiing
- The simple-backdoor.php file can be utilized in the URL and can be used to execute commands on the PHP server.
  - The syntax I used in the URL to execute commands was ```http://127.0.0.1:8090/simple-backdoor.php?cmd=COMMAND_HERE```

