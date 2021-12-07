## Brief Summary
In this lab, I installed Ansible on a linux workstation and used it to establish an SSH connection to a CentOS server and install nginx onto it.

## How to install and configure Ansible
* Before using Ansible, you must generate an SSH key using the command, ```ssh-keygen -t rsa -b 4096```
* You can copy the key to the remote systems by typing a command with the following syntax ```ssh-copy-id DOMAINUSER@FQDN_OF_REMOTESYSTEM```
* To install Ansible, run the command ```sudo apt install ansible```
* You can edit the contents of your Ansible inventory by editing the /etc/ansible/hosts file.
* In the /etc/ansible/hosts file, I added the two CentOS7 servers I would be using Ansible to SSH onto. 
* After adding to the hosts file, you can test that ansible can connect to the remote systems by running the following command to ping the system, ```ansible all -m ping -u DOMAINUSER```

## Installing nginx with Ansible
* Use the following playbook file to install nginx, located [here](https://tinyurl.com/3nf9tb95)

