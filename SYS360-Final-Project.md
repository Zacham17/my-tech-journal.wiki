# Overview
This final project involves building an environment in AWS using EC2 Instances, two subnets(one public, and one private), a NAT Gateway, and an Internet Gateway. This project also involves building a LAMP stack using the EC2 instances in the environment.

# Part 1 - Networking and LAMP Stack
Part one of this project involves networking configuration and the building of the LAMP stack. This section will involve the steps that I took to implement each aspects of the networking and LAMP Stack.

## VPC Creation
**Step 1:**\
From the VPC console, select create VPC


**Step 2:**\
Add the following details:
- **Name:** ```ZMorrisFinalVPC```
- **IPv4 CIDR:** ```10.10.0.0/16```


**Step 3:**\
Click Create VPC to create the VPC.


## Adding Subnets
To start adding subnets, in of the VPC console the left pane, select Subnets

### **For Public Subnet:**
**Step 1:**\
Select Create Subnet

For the VPC ID choose ```ZMorrisFinalVPC```

Set the following details for the VPC:
- **Name:** ```FinalSubnetPublic```
- **Availability Zone:** ```us-east-1a```
- **IPv4 CIDR block:** ```10.10.0.0/16```
- **IPv4 subnet CIDR block:** ```10.10.10.0/24```

**Step 2:**\
Click Create Subnet to create the subnet

### **For Private Subnet:**
**Step 1:**\
Select Create Subnet

**Step 2:**\
For the VPC ID choose ```ZMorrisFinalVPC```:

**Step 3:**\
Set the following details for the Subnet:
- **Name:** ```FinalSubnetPrivate```
- **Availability Zone:** ```us-east-1b```
- **IPv4 CIDR block:** ```10.10.0.0/16```
- **IPv4 subnet CIDR block:** ```10.10.15.0/24```

**Step 4:**\
Click Create Subnet to create the subnet


## Internet Gateways Configuration:
**Step 1:**\
In the left pane, click “Internet Gateways”

**Step 2:**\
Click Create Internet Gateway

**Step 3:**\
Set the Name Tag: ```ZMorrisFinalIGW```

**Step 4:**\
Click “Create Internet Gateway” to create the IGW.


## Attach IGW to VPC:
**Step 1:**\
Select the “ZMorrisFinalIGW” Internet Gateway from the list

**Step 2:**\
Select Actions > Attach to VPC

**Step 3:**\
Choose the VPC with ZMorrisFinalVPC in the name

**Step 4:**\Click “Attach Internet Gateway”



## Create Route Tables:

**Step 1:**\
Click Route Tables in the left pane

### **Public Route Table:**
**Step 1:**\
Click Create Route Table

**Step 2:**\
Add Details to the route table:
- **Name Tag:** ```FinalPublicRouteTable```
- **VPC:** Select ```ZMorrisFinalVPC``` from the list

**Step 3:**\
Click Create Route Table

### **Private Route Table:**
**Step 1:**\
Click Create Route Table

**Step 2:**\
Add Details:
- **Name Tag:** ```FinalPrivateRouteTable```
- **VPC:** Select ```ZMorrisFinalVPC``` from the list

**Step 3:**\
Click Create Route Table




## Subnet Associations:
The following section explains how to configure subnet associations for both the private and public subnets

### Public:
**Step 1:**\
In the Route tables list, check the box for the PublicRouteTable

**Step 2:**\
In the bottom pane, select the subnet associations tab, and click Edit Subnet Associations

**Step 3:**\
Select “FinalSubnetPublic” from the list, and click Save Associations.

### Private:
**Step 1:**\
In the Route tables list, check the box for the PrivateRouteTable

**Step 2:**\
In the bottom pane, select the subnet associations tab, and click Edit Subnet Associations

**Step 3:**\
Select “FinalSubnetPrivate” from the list, and click Save Associations.


## Allow Internet traffic to the VPC:
**Step 1:**\
Select the Public Route table from the list, go to the routes tab, and select edit routes

**Step 2:**\
Click Add Route

**Step 3:**\
Specify the following values:
- **Destination:** ```0.0.0.0/0```
- **Target:** Select Internet Gateway from the dropdown menu and choose the ```ZMorrisFinalIGW``` option from the list.

**Step 4:**\
Click Save Changes


## Create Elastic IPs

**Step 1:**\
Go to the EC2 Console

**Step 2:**\
In the left pane, click Elastic IP addresses

**Step 3:**\
Click Allocate Elastic IP Address
> 💡 Make sure us-east-1 is selected at the border group

**Step 4:**\
For the tags, add a tag with the following info:
- **Key:** Name
- **Value:** WebElasticIP

**Step 5:**\
Click Allocate Elastic IP Address

**Step 6:**\
Add another Elastic IP. Start by clicking "Allocate Elastic IP address".

**Step 7:**\Make sure us-east-1 is selected at the border group

**Step 8:**\
For the tags, add a tag with the following info:
- **Key:** Name
- **Value:** JumpboxElasticIP


## Create a NAT Gateway for the Public Subnet
**Step 1:**\
Go to the VPC Console in AWS

**Step 2:**\
In the left pane, click NAT gateways

**Step 1:**\Click Create NAT Gateway

Name: FinalNATGateway
Subnet: FinalSubnetPublic
Click “Allocate Elastic IP”

Click Create NAT Gateway.


Updating Private Subnet Routing Table to use NAT Gateway:
Click Route tables in the left pane

Click the check box for FinalPrivateRouteTable

In the bottom pane, go to the routes tab and click edit routes.

Click Add Route

Set the following options:
Destination: 0.0.0.0/0
Target: Select NAT Gateway from the dropdown menu to select the NAT Instance id #



## Security Groups:
In the EC2 or VPC console, select Security groups from the left pane

### Web Security Group:
Click Create security group

Enter Details:
	Security Group Name: WebSecurityGroup
	VPC Info: ZMorrisFinalVPC

Inbound Rules:
Rule 1
Type: HTTP
Source Type: Anywhere-IPv4

Rule 2
Type: SSH
Source Type: Custom
Source: 10.0.0.30/32


Click Create security group









### Jump Security Group:
Click Create security group

Enter Details:
	Security Group Name: JumpSecurityGroup
	VPC Info: ZMorrisFinalVPC

Inbound Rules:
Rule 2
Type: SSH
Source Type: Source Type: Anywhere-IPv4

Click Create security group




### Database Security Group
Click Create security group

Enter Details:
	Security Group Name: DBSecurityGroup
	VPC Info: ZMorrisFinalVPC

Inbound Rules:
Rule 1
Type: SSH
Source Type: Custom
Source: 10.10.10.30/32
Rule 2
Type: Custom
Protocol: TCP
Port Range: 3306
Source Type: Custom
Source: 10.10.10.25/32


Click Create security group




## Create Instances:
Go to the EC2 Console

In the left pane, click Instances


### Web Server Instance
Click Launch Instance

Change Details:
Name: FinalEC2Web
OS Image: Amazon Linux 2 AMI(HVM) Free Tier Eligible
Instance Type: t2.micro
Keypair: ZM_funkey

Under Network Settings:
	VPC: ZMorrisFinalVPC
	Subnet: FinalSubnetPublic
	Auto-assign public IP: Disable
	Security Group: WebSecurity group

Under Advanced Network Configuration:
	Primary IP: 10.10.10.25
	

Click Launch Instance


### Jump Box Instance
Click Launch Instance

Change Details:
Name: FinalEC2Jump
OS Image: Amazon Linux 2 AMI(HVM) Free Tier Eligible
Instance Type: t2.micro
Keypair: ZM_funkey

Under Network Settings:
	VPC: ZMorrisFinalVPC
	Subnet: FinalSubnetPublic
Auto-assign public IP: Disable
	Security Group: JumpSecurity group

Under Advanced Network Configuration:
	Primary IP: 10.10.10.30

Click Launch Instance



### Database Instance
Click Launch Instance

Change Details:
Name: FinalEC2Database
OS Image: Amazon Linux 2 AMI(HVM) Free Tier Eligible
Instance Type: t2.micro
Keypair: ZM_funkey

Under Network Settings:
	VPC: ZMorrisFinalVPC
	Subnet: FinalSubnetPrivate
	Auto-assign public IP: Disable
	Security Group: DBSecurity group

Under Advanced Network Configuration:
	Primary IP: 10.10.15.60


Click Launch Instance



## Associate Elastic IPs
In the left pane, select Elastic IPs

Check the box for the Elastic IP for the Web Instance(WebElasticIP)

Click Actions > Associate Elastic IP Address

	Resource Type: Instance
	Instance: Select the FinalEC2Web instance from the list
	Private IP Address: Select 10.10.10.25 from the list

Click Associate
Check the box for the Elastic IP for the Jumpbox Instance(JumpboxElasticIP)

Click Actions > Associate Elastic IP Address

	Resource Type: Instance
	Instance: Select the FinalEC2Web instance from the list
	Private IP Address: Select 10.10.10.30 from the list

Click Associate



## Configure EC2-Web and EC2-MySQL as a LAMP Stack

### EC2 Web: Install Apache and PHP

SSH Into the EC2-Web Instance

Update Packages
[ec2-user ~]$ sudo yum update -y

Install Apache:
[ec2-user ~]$ sudo yum install httpd


Install PHP:
[ec2-user ~]$ sudo amazon-linux-extras install -y php7.2

Start and Enable Apache:
[ec2-user ~]$ sudo systemctl start httpd
[ec2-user ~]$ sudo systemctl enable httpd




### EC2 Database: Install MariaDB for MySQL

Update Packages
[ec2-user ~]$ sudo yum update -y

Install Mariadb and PHP
[ec2-user ~]$ sudo amazon-linux-extras install -y lamp-mariadb10.2-php7.2 php7.2

Install MariaDB server:
[ec2-user ~]$ sudo yum install -y mariadb-server






Start the MariaDB Server:
[ec2-user ~]$ sudo systemctl start mariadb


Run a Secure Installation of MySQL
[ec2-user ~]$ sudo mysql_secure_installation


When prompted, type a password for the root account.
Type the current root password. By default, the root account does not have a password set. Press Enter.
Type Y to set a password, and type a secure password twice. . Make sure to store this password in a safe place.
Type Y to remove the anonymous user accounts.
Type Y to disable the remote root login.
Type Y to remove the test database.
Type Y to reload the privilege tables and save your changes.

 Set the MariaDB server to start at every boot, type the following command.
[ec2-user ~]$ sudo systemctl enable mariadb


Login to database as root user:
[ec2-user ~]$ mysql -u root -p


Create a user for wordpress:
MariaDB [(none)]> CREATE USER 'wordpressuser'@'10.10.10.25' IDENTIFIED BY 'password';

Create a database for wordpress:
MariaDB [(none)]> CREATE DATABASE wordpressdb;

Grant Privileges to Wordpress User:
MariaDB [(none)]> GRANT ALL PRIVILEGES ON wordpressdb.* TO 'wordpressuser'@'10.10.10.25' IDENTIFIED BY 'password';




Update Privilege Changes:
MariaDB [(none)]> FLUSH PRIVILEGES;


Exit MySQL:
MariaDB [(none)]> exit



### EC2 Web: Install Wordpress

Install Wordpress:
[ec2-user ~]$ wget https://wordpress.org/latest.tar.gz

Unzip the Wordpress Download:
[ec2-user ~]$ tar -xzvf latest.tar.gz


Copy the Wordpress Config:
[ec2-user ~]$ cp wordpress/wp-config-sample.php wordpress/wp-config.php

Edit wp-config.php file:
[ec2-user ~]$ nano wordpress/wp-config.php


Change config settings:
// ** MySQL settings - You can get this info from your web host ** //
/** The name of the database for WordPress */
define('DB_NAME', 'wordpressdb');

/** MySQL database username */
define('DB_USER', 'wordpressuser');

/** MySQL database password */
define('DB_PASSWORD', 'password');

/** Database hostname */
define( 'DB_HOST', '10.10.15.60' );


Go to this link to generate salts for the Authentication keys and salts:
https://api.wordpress.org/secret-key/1.1/salt/ 

Paste the content in the section of wp-content.php that looks like this.\
![image](https://github.com/Zacham17/my-tech-journal/assets/70924115/1c9e9a6f-4a5b-48ea-b194-3146cfed78e6)



Copy the contents of the wordpress directory to /var/www/html/
[ec2-user ~]$ sudo cp -r wordpress/* /var/www/html/


Edit httpd.conf
[ec2-user ~]$ sudo nano /etc/httpd/conf/httpd.conf

Find the section that starts with <Directory "/var/www/html">. Change the AllowOverride None line in the above section to read AllowOverride All


Install php dependency:
[ec2-user ~]$ sudo yum install php-gd

Change file Permissions:
Grant file ownership of /var/www and its contents to the apache user.

[ec2-user ~]$ sudo chown -R apache /var/www

Grant group ownership of /var/www and its contents to the apache group.


[ec2-user ~]$ sudo chgrp -R apache /var/www

Change the directory permissions of /var/www and its subdirectories to add group write permissions and to set the group ID on future subdirectories.
[ec2-user ~]$ sudo chmod 2775 /var/www 
[ec2-user ~]$ find /var/www -type d -exec sudo chmod 2775 {} \;

Recursively change the file permissions of /var/www and its subdirectories to add group write permissions.
[ec2-user ~]$ find /var/www -type f -exec sudo chmod 0664 {} \;


Restart Apache:
[ec2-user ~]$ sudo systemctl restart httpd


In a browser, navigate to the web server public IP address. You should see a wordpress page to finish installation:


Fill in the Information to finish installation:

Site Title: ZMorrisFinalSite
Username: zmorriswpadmin
Password: F1n4lW0rd_P4$$
Your Email: Provide an email address
Check “Discourage search engines from indexing this site”

Click “Install WordPress”. You should see a Success page. Click “Log In” and use the credentials you just made to log in

You should see a wordpress dashboard when you log in.



For Testing:
On the Web Server and the jumpbox, install “nc”

Nc from Web Server to Database on tcp/3306(should be successful)
[ec2-user ~]$ nc -v -z 10.10.15.60 3306

Nc from Jump Box to Database on tcp/3306(Should Fail)
[ec2-user ~]$ nc -v -z 10.10.15.60 3306

# Part 2 - Incorporating CloudWatch and CloudTrail
Part two of this project involves...