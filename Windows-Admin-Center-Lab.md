# Pre-Lab Configurations
The systems used in this lab are AD01, FS01, and WKS1 They all need to be configured as follows:
### AD01
On the LAN Network
- EST Timezone
- Manual Windows Updates(can be checked using sconfig in cmd)
- Hostname set to ad01-zachary
- Set the IP address to 10.0.5.5/24
- Install AD/DS and DHCP on the Server(this is done in the Add Roles and Features option in Server Manager)
  - Configure the domain once AD/DS is installed. My domain is zachary.local
  - Configure DHCP with a scope once it is installed. My scope is 10.0.5.150-10.0.5.200
- In Tools > Active Directory Users and Computers, add a named Domain administrator and Domain user.(Make sure to add users to the respective groups)

### FS01
- On the LAN Network
- EST Timezone
- Manual Windows Updates(can be checked using sconfig in cmd)
- Hostname set to fs01-zachary
- Set the IP address to 10.0.5.7/24
- Join the zachary.local domain

### WKS1
- On the LAN Network
- Hostname set to wks1-zachary
- Set the IP address to use DHCP
- Join the zachary.local domain


# Windows Admin Center
Windows Admin Center is a tool that can be used to remotely manage windows servers.

## Installation
1. On fs01-zachary open Server Manager. A popup window should appear suggesting the use of Windows Admin Center. Click the link in that window and download Windows Admin Center from the website.

2. Run the downloaded installer using default settings.


## Adding Devices
1. In the browser navigate to https://fs01-zachary.zachary.local. This should pull  up the Windows Admin Center. Log in using the domain administrator credentials.

2. Devices can be added by clicking the “ADD” button. Add Wks1 and AD01 using this feature. Both systems can be searched for using active directory.

After adding ad01 and wks1, you should see something that looks similar to the screenshot below
![image](https://github.com/Zacham17/my-tech-journal/assets/70924115/a32dab94-20b7-4fc9-85c2-6e99514714da)


## Adding Extensions
The Active Directory and DNS extension will be added to Windows Admin Center. The following steps explain how to do this.
