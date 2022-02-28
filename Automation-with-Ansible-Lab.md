# Summary
In this lab, I used ansible to practice using playbooks to deploy software on windows and Linux Systems

## Initial Configurations
- Configure 3 VMs:
  - Controller VM
  - Ansible1 VM
  - Ansible2 VM
- Make sure they are all configured properly and check connectivity using ping and nslookup
- Make sure there is a sudo user called "deployer" on each system and they all have the same password.

## Installing and Configuring Ansible(All done on Controller01 VM)
- To install ansible along with other features, use the command ```sudo apt install ansible sshpass python3-paramiko```
- Create a file on all 3 linux systems using the command ```mkdir /etc/dudoers/sys265```
- Edit the file you just created to contain the following:
```deployer        ALL=(ALL)       NOPASSWD: ALL```
- Create an RSA keypair with a passphrase and copy it to the deployer accounts on ansible:
  - Type ```ssh-keygen``` to generate the keypair
  - Leave the save file as default by just pressing enter
  - Enter a password 
  - Copy the public key to each ansible VM using a command with the syntax ```ssh-copy-id deployer@ansibleXX-morris```
- Enter the following commands
  - ```eval $(ssh-agent)```
  - ```ssh-add -t 14400```
- Now you can ssh into the ansible VMs using the ssh command

## Using Ansible
- On the controller VM, make the following directory structure in the deployer home folder: ansible/roles/
- In the deployer home directory, create an ```inventory.txt``` file containing the hostnames of the ansible VMs
- To test that this worked, use ```ansible all -m ping -i inventory.txt``` to ping each ansible VM
- In the inventory.txt file, you can specify groups by placing [GROUPNAME] above the hosts that you want in that group. You replace GROUPNAME, with whatever you want to name the group

## Installing and Running an Ansible Playbook 
- Use the command ```ansible-galaxy install semuadmin.webmin -p roles/``` to download the webmin ansible playbook and configuration
- Put an Ansible VM in a group called Webmin in the inventory.txt file.
- create a ```webmin.yml``` file within the roles directory
- Edit the ```webmin.yml``` file to reflect the following:
```
---
- name: webmin SYS265
  hosts: webmin
  become: true
  vars:
    install_utilities: false
    firewalld_enable: true
  roles:
  - semuadmin.webmin

  tasks:
  - name: add firewall rule
    firewalld:
      port: 10000/tcp
      permanent: true
      state: enabled
```
- Before Running, in a webmin.yml file in the roles/semuadmin.webmin/tasks directory, change"RedHat" to "Rocky" if ansible2 is a Rocky OS
- Run the playbook with the command ```ansible-playbook -i inventory.txt roles/webmin.yml```

## Loggin into webmin
- On a browser, navigate to a URL similar to this: ```ansible02-morris.morris.local:10000```
- You should se a webmin login page. Log in using the root credentials on the ansible2 VM
- You will see a dashboard for system information

## Ansible Galaxy
** ADD MORE **

## Preparing Windows for SSH
- In a powershell administrative window, type the following commands:
  - ```Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0```
  - ```Start-Service sshd```
  - ```Set-Service -Name sshd -StartupType 'Automatic'```
  - ```Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true```
  - ```New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force```
- Those commands add SSH capabilities to Windows and make Powershell the default shell for SSH






