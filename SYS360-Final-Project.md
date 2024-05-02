# Overview
This final project involves building an environment in AWS using EC2 Instances, two subnets(one public, and one private), a NAT Gateway, and an Internet Gateway. This project also involves building a LAMP stack using the EC2 instances in the environment.

### Quick Access Links:
- [Part 1 - Environment Setup and LAMP Stack](https://github.com/Zacham17/my-tech-journal/wiki/SYS360-Final-Project#part-1---networking-and-lamp-stack)
  - [Part 1 Devilerable Screenshots](https://github.com/Zacham17/my-tech-journal/wiki/SYS360-Final-Project#screenshot-deliverables-for-part-1)
<br>  

- [Part 2 - Incorporating Cloudwatch and Cloudtrail](https://github.com/Zacham17/my-tech-journal/wiki/SYS360-Final-Project#part-2---incorporating-cloudwatch-and-cloudtrail)
  - [Part 2 - Cloudwatch Screenshots](https://github.com/Zacham17/my-tech-journal/wiki/SYS360-Final-Project#part-2-cloudwatch-screenshots)
  - [Part 2 - Cloudtrail Screenshots](https://github.com/Zacham17/my-tech-journal/wiki/SYS360-Final-Project#part-2-cloudtrail-screenshots)



# Part 1 - Networking and LAMP Stack
Part one of this project involves networking configuration and the building of the LAMP stack. This section will involve the steps that I took to implement each aspects of the networking and LAMP Stack.

## VPC Creation
**Step 1:**\
From the VPC console, select create VPC
<br>  


**Step 2:**\
Add the following details:
- **Name:** ```ZMorrisFinalVPC```
- **IPv4 CIDR:** ```10.10.0.0/16```
<br>  



**Step 3:**\
Click Create VPC to create the VPC.
<br>  



## Adding Subnets
To start adding subnets, in of the VPC console the left pane, select Subnets

### <ins>**For Public Subnet:**</ins>
**Step 1:**\
Select Create Subnet

For the VPC ID choose ```ZMorrisFinalVPC```

Set the following details for the VPC:
- **Name:** ```FinalSubnetPublic```
- **Availability Zone:** ```us-east-1a```
- **IPv4 CIDR block:** ```10.10.0.0/16```
- **IPv4 subnet CIDR block:** ```10.10.10.0/24```
<br>  


**Step 2:**\
Click Create Subnet to create the subnet
<br>  


### <ins>**For Private Subnet:**</ins>
**Step 1:**\
Select Create Subnet
<br>  


**Step 2:**\
For the VPC ID choose ```ZMorrisFinalVPC```:
<br>  


**Step 3:**\
Set the following details for the Subnet:
- **Name:** ```FinalSubnetPrivate```
- **Availability Zone:** ```us-east-1b```
- **IPv4 CIDR block:** ```10.10.0.0/16```
- **IPv4 subnet CIDR block:** ```10.10.15.0/24```
<br>  


**Step 4:**\
Click Create Subnet to create the subnet
<br>  



## Internet Gateways Configuration:
**Step 1:**\
In the left pane, click “Internet Gateways”
<br>  


**Step 2:**\
Click Create Internet Gateway
<br>  


**Step 3:**\
Set the Name Tag: ```ZMorrisFinalIGW```
<br>  


**Step 4:**\
Click “Create Internet Gateway” to create the IGW.
<br>  



## Attach IGW to VPC:
**Step 1:**\
Select the “ZMorrisFinalIGW” Internet Gateway from the list
<br>  


**Step 2:**\
Select Actions > Attach to VPC
<br>  


**Step 3:**\
Choose the VPC with ZMorrisFinalVPC in the name
<br>  


**Step 4:**\Click “Attach Internet Gateway”
<br>  




## Create Route Tables:

**Step 1:**\
Click Route Tables in the left pane
<br>  


### <ins>**Public Route Table:**</ins>
**Step 1:**\
Click Create Route Table
<br>  


**Step 2:**\
Add Details to the route table:
- **Name Tag:** ```FinalPublicRouteTable```
- **VPC:** Select ```ZMorrisFinalVPC``` from the list
<br>  


**Step 3:**\
Click Create Route Table
<br>  


### <ins>**Private Route Table:**</ins>
**Step 1:**\
Click Create Route Table
<br>  


**Step 2:**\
Add Details:
- **Name Tag:** ```FinalPrivateRouteTable```
- **VPC:** Select ```ZMorrisFinalVPC``` from the list
<br>  


**Step 3:**\
Click Create Route Table
<br>  



## Subnet Associations:
The following section explains how to configure subnet associations for both the private and public subnets

### <ins>Public:</ins>
**Step 1:**\
In the Route tables list, check the box for the PublicRouteTable
<br>  


**Step 2:**\
In the bottom pane, select the subnet associations tab, and click Edit Subnet Associations
<br>  


**Step 3:**\
Select “FinalSubnetPublic” from the list, and click Save Associations.
<br>  


### <ins>Private:</ins>
**Step 1:**\
In the Route tables list, check the box for the PrivateRouteTable
<br>  


**Step 2:**\
In the bottom pane, select the subnet associations tab, and click Edit Subnet Associations
<br>  


**Step 3:**\
Select “FinalSubnetPrivate” from the list, and click Save Associations.
<br>  



## Allow Internet traffic to the VPC:
**Step 1:**\
Select the Public Route table from the list, go to the routes tab, and select edit routes
<br>  


**Step 2:**\
Click Add Route
<br>  


**Step 3:**\
Specify the following values:
- **Destination:** ```0.0.0.0/0```
- **Target:** Select Internet Gateway from the dropdown menu and choose the ```ZMorrisFinalIGW``` option from the list.
<br>  


**Step 4:**\
Click Save Changes
<br>  



## Create Elastic IPs

**Step 1:**\
Go to the EC2 Console
<br>  


**Step 2:**\
In the left pane, click Elastic IP addresses
<br>  


**Step 3:**\
Click Allocate Elastic IP Address
> 💡 Make sure us-east-1 is selected at the border group
<br>  


**Step 4:**\
For the tags, add a tag with the following info:
- **Key:** Name
- **Value:** WebElasticIP
<br>  


**Step 5:**\
Click Allocate Elastic IP Address
<br>  


**Step 6:**\
Add another Elastic IP. Start by clicking "Allocate Elastic IP address".
<br>  


**Step 7:**\Make sure us-east-1 is selected at the border group
<br>  


**Step 8:**\
For the tags, add a tag with the following info:
- **Key:** Name
- **Value:** JumpboxElasticIP
<br>  



## Create a NAT Gateway for the Public Subnet
**Step 1:**\
Go to the VPC Console in AWS
<br>  


**Step 2:**\
In the left pane, click NAT gateways
<br>  


**Step 3:**\
Click Create NAT Gateway
<br>  


**Step 4:**\
Use the following details:
- **Name:** ```FinalNATGateway```
- **Subnet:** ```FinalSubnetPublic```
<br>  


**Step 5:**\
Click “Allocate Elastic IP”
<br>  


**Step 6:**\
Click "Create NAT Gateway".
<br>  



## Updating Private Subnet Routing Table to use NAT Gateway:
**Step 1:**\
Click Route tables in the left pane
<br>  


**Step 2:**\
Click the check box for FinalPrivateRouteTable
<br>  


**Step 3:**\
In the bottom pane, go to the routes tab and click edit routes.
<br>  


**Step 4:**\
Click Add Route
<br>  


**Step 5:**\
Set the following options:
- **Destination:** ```0.0.0.0/0```
- **Target:** Select NAT Gateway from the dropdown menu to select the NAT Instance id #
<br>  




## Security Groups:
In the EC2 or VPC console, select Security groups from the left pane. From here, we will set up a security group for each instance.

### <ins>Web Security Group:</ins>
**Step 1:**\
Click Create security group
<br>  


**Step 2:**\
Enter Details:
- **Security Group Name:** ```WebSecurityGroup```
- **VPC Info:** ```ZMorrisFinalVPC```
<br>  


**Step 3:**\
Set Inbound Rules:
<br>  


- **Rule 1**
  - Type: HTTP
  - Source Type: Anywhere-IPv4

- **Rule 2**
  - Type: SSH
  - Source Type: Custom
  - Source: ```10.0.0.30/32```

<br>  


**Step 4:**\
Click Create security group
<br>  




### <ins>Jumpbox Security Group:</ins>
**Step 1:**\
Click Create security group
<br>  


**Step 2:**\
Enter Details:
- **Security Group Name:** ```JumpSecurityGroup```
- **VPC Info:** ```ZMorrisFinalVPC```
<br>  


**Step 3:**\
Create Inbound Rules:
- **Rule 1**
  - Type: SSH
  - Source Type: Source Type: Anywhere-IPv4
<br>  


**Step 4:**\Click Create security group
<br>  



### <ins>Database Security Group</ins>
**Step 1:**\
Click Create security group
<br>  


**Step 2:**\
Enter Details:
- **Security Group Name:** ```DBSecurityGroup```
- **VPC Info:** ```ZMorrisFinalVPC```
<br>  


**Step 1:**\Inbound Rules:
- **Rule 1**
Type: SSH
  - Source Type: Custom
  - Source: ```10.10.10.30/32```
- **Rule 2**
  - Type: Custom
  - Protocol: TCP
  - Port Range: 3306
  - Source Type: Custom
  - Source: ```10.10.10.25/32```
<br>  



**Step 4:**\
Click Create security group
<br>  



## Create Instances:
**Step 1:**\
Go to the EC2 Console
<br>  


**Step 2:**\
In the left pane, click Instances

The next subsections outline how to create each instance.


### <ins>Create Web Server Instance</ins>
**Step 1:**\
Click Launch Instance
<br>  


**Step 2:**\
Change Details:
- **Name:** FinalEC2Web
- **OS Image:** Amazon Linux 2 AMI(HVM) Free Tier Eligible
- **Instance Type:** t2.micro
- **Keypair:** ZM_funkey
<br>  


**Step 3:**\
Under Network Settings:
- **VPC:** ZMorrisFinalVPC
- **Subnet:** FinalSubnetPublic
- **Auto-assign public IP:** Disable
- **Security Group:** WebSecurity group
<br>  


**Step 4:**\
Under Advanced Network Configuration:
- **Primary IP:** 10.10.10.25
> 💡 This sets the private IP
<br>  



**Step 5:**\
Click Launch Instance
<br>  



### <ins>Create Jump Box Instance</ins>
**Step 1:**\
Click Launch Instance
<br>  


**Step 2:**\
Change Details:
- **Name:** FinalEC2Jump
- **OS Image:** Amazon Linux 2 AMI(HVM) Free Tier Eligible
- **Instance Type:** t2.micro
- **Keypair:** ZM_funkey
<br>  


**Step 3:**\
Under Network Settings:
- **VPC:** ZMorrisFinalVPC
- **Subnet:** FinalSubnetPublic
- **Auto-assign public IP:** Disable
- **Security Group:** JumpSecurity group
<br>  


**Step 4:**\
Under Advanced Network Configuration:
- **Primary IP:** 10.10.10.30
> 💡 This sets the private IP
<br>  


**Step 5:**\
Click Launch Instance
<br>  




### <ins>Database Instance</ins>
**Step 1:**\
Click Launch Instance
<br>  


**Step 2:**\
Change Details:
- **Name:** FinalEC2Database
- **OS Image:** Amazon Linux 2 AMI(HVM) Free Tier Eligible
- **Instance Type:** t2.micro
- **Keypair:** ZM_funkey
<br>  


**Step 3:**\
Under Network Settings:
- **VPC:** ZMorrisFinalVPC
- **Subnet:** FinalSubnetPrivate
- **Auto-assign public IP:** Disable
- **Security Group:** DBSecurity group
<br>  


**Step 4:**\
Under Advanced Network Configuration:
- **Primary IP:** 10.10.15.60
> 💡 This sets the private IP
<br>  


**Step 5:**\
Click Launch Instance
<br>  




## Associate Elastic IPs
**Step 1:**\
In the left pane, select Elastic IPs
<br>  


**Step 2:**\
Check the box for the Elastic IP for the Web Instance(WebElasticIP)
<br>  


**Step 3:**\
Click Actions > Associate Elastic IP Address
<br>  


**Step 4:**\
Set the following details
- **Resource Type:** Instance
- **Instance:** Select the FinalEC2Web instance from the list
- **Private IP Address:** Select 10.10.10.25 from the list
<br>  


**Step 5:**\
Click Associate
<br>  


**Step 6:**\
Check the box for the Elastic IP for the Jumpbox Instance(JumpboxElasticIP)
<br>  


**Step 7:**\
Click Actions > Associate Elastic IP Address
<br>  


**Step 8:**\
Set the following details	
- **Resource Type:** Instance
- **Instance:** Select the FinalEC2Jump instance from the list
- **Private IP Address:** Select 10.10.10.30 from the list
<br>  


**Step 9:**\
Click Associate
<br>  




## Configure EC2-Web and EC2-MySQL as a LAMP Stack
This section explains the process of configuring the LAMP stack and shows the commands used..

### EC2 Web: Install Apache and PHP

**Step 1:**\
SSH Into the EC2-Web Instance
<br>  


**Step 2:**\
Update Packages
```
[ec2-user ~]$ sudo yum update -y
```
<br>  


**Step 3:**\
Install Apache:
```
[ec2-user ~]$ sudo yum install httpd
```
<br>  



**Step 4:**\
Install PHP:
```
[ec2-user ~]$ sudo amazon-linux-extras install -y php7.2
```
<br>  


**Step 5:**\
Start and Enable Apache:
```
[ec2-user ~]$ sudo systemctl start httpd
```
```
[ec2-user ~]$ sudo systemctl enable httpd
```
<br>  



### <ins>EC2 Database: Install MariaDB for MySQL</ins>

**Step 1:**\
Update Packages
```
[ec2-user ~]$ sudo yum update -y
```
<br>  


**Step 2:**\
Install Mariadb and PHP
```
[ec2-user ~]$ sudo amazon-linux-extras install -y lamp-mariadb10.2-php7.2 php7.2
```
<br>  


**Step 3:**\
Install MariaDB server:
```
[ec2-user ~]$ sudo yum install -y mariadb-server
```
<br>  


**Step 4:**\
Start the MariaDB Server:
```
[ec2-user ~]$ sudo systemctl start mariadb
```
<br>  


**Step 5:**\
Run a Secure Installation of MySQL
```
[ec2-user ~]$ sudo mysql_secure_installation
```

- When prompted, type a password for the root account, which by default is blank, so you can press enter
- Type Y to set a password, and type a secure password twice. . Make sure to store this password in a safe place.
- Type Y to remove the anonymous user accounts.
- Type Y to disable the remote root login.
- Type Y to remove the test database.
- Type Y to reload the privilege tables and save your changes.
<br>  


**Step 6:**\
Set the MariaDB server to start at every boot, type the following command.
```
[ec2-user ~]$ sudo systemctl enable mariadb
```
<br>  


**Step 7:**\
Login to database as root user:
```
[ec2-user ~]$ mysql -u root -p
```
<br>  


**Step 8:**\
Create a user for wordpress:
```
MariaDB [(none)]> CREATE USER 'wordpressuser'@'10.10.10.25' IDENTIFIED BY 'password';
```
<br>  


**Step 9:**\
Create a database for wordpress:
```
MariaDB [(none)]> CREATE DATABASE wordpressdb;
```
<br>  


**Step 10:**\
Grant Privileges to Wordpress User:
```
MariaDB [(none)]> GRANT ALL PRIVILEGES ON wordpressdb.* TO 'wordpressuser'@'10.10.10.25' IDENTIFIED BY 'password';
```
<br>  


**Step 11:**\
Update Privilege Changes:
```
MariaDB [(none)]> FLUSH PRIVILEGES;
```
<br>  


**Step 12:**\
Exit MySQL:
```
MariaDB [(none)]> exit
```


### <ins>EC2 Web: Install Wordpress</ins>

**Step 1:**\
Install Wordpress:
```
[ec2-user ~]$ wget https://wordpress.org/latest.tar.gz
```
<br>  


**Step 2:**\
Unzip the Wordpress Download:
```
[ec2-user ~]$ tar -xzvf latest.tar.gz
```
<br>  


**Step 3:**\
Copy the Wordpress Config:
```
[ec2-user ~]$ cp wordpress/wp-config-sample.php wordpress/wp-config.php
```
<br>  


**Step 4:**\
Edit wp-config.php file:
```
[ec2-user ~]$ nano wordpress/wp-config.php
```

Change config settings in the wp-config.php file my changing the following code.
```
// ** MySQL settings - You can get this info from your web host ** //
/** The name of the database for WordPress */
define('DB_NAME', 'wordpressdb');

/** MySQL database username */
define('DB_USER', 'wordpressuser');

/** MySQL database password */
define('DB_PASSWORD', 'password');

/** Database hostname */
define( 'DB_HOST', '10.10.15.60' );
```

Go to this link to generate salts for the Authentication keys and salts:
https://api.wordpress.org/secret-key/1.1/salt/ 


Paste the content generated by the link in the section of wp-config.php that looks like this.\
![image](https://github.com/Zacham17/my-tech-journal/assets/70924115/1c9e9a6f-4a5b-48ea-b194-3146cfed78e6)
<br>  


**Step 5:**\
Copy the contents of the wordpress directory to /var/www/html/
```
[ec2-user ~]$ sudo cp -r wordpress/* /var/www/html/
```
<br>  


**Step 6:**\
Edit httpd.conf
```
[ec2-user ~]$ sudo nano /etc/httpd/conf/httpd.conf
```

Find the section that starts with <Directory "/var/www/html">. Change the ```AllowOverride None``` line in the above section to read ```AllowOverride All```
<br>  



**Step 7:**\
Install php dependency:
```
[ec2-user ~]$ sudo yum install php-gd
```
<br>  


**Step 8:**\
Change file Permissions:

Grant file ownership of /var/www and its contents to the apache user.
```
[ec2-user ~]$ sudo chown -R apache /var/www
```
<br>  

Grant group ownership of /var/www and its contents to the apache group.
```
[ec2-user ~]$ sudo chgrp -R apache /var/www
```
<br>  

Change the directory permissions of /var/www and its subdirectories to add group write permissions and to set the group ID on future subdirectories.
```
[ec2-user ~]$ sudo chmod 2775 /var/www 
```
```
[ec2-user ~]$ find /var/www -type d -exec sudo chmod 2775 {} \;
```
<br>  

Recursively change the file permissions of /var/www and its subdirectories to add group write permissions.
```
[ec2-user ~]$ find /var/www -type f -exec sudo chmod 0664 {} \;
```
<br>  


**Step 9:**\
Restart Apache:
```
[ec2-user ~]$ sudo systemctl restart httpd
```
<br>  


**Step 10:**\
In a browser, navigate to the web server public IP address. You should see a wordpress page to finish installation:


Fill in the Information to finish installation:
- Site Title: ZMorrisFinalSite
- Username: YOUR_USERNAME
- Password: YOUR_PASSWORD
- Your Email: Provide an email address
- Check “Discourage search engines from indexing this site”
<br>  


**Step 11:**\
Click “Install WordPress”. You should see a Success page. Click “Log In” and use the credentials you just made to log in

You should see a wordpress dashboard when you log in. It should look like the following screenshot:\
![image](https://github.com/Zacham17/my-tech-journal/assets/70924115/bdbb2eae-7ab3-4975-aa8b-dc737232acac)
<br>  



### <ins>For Testing:</ins>
On the Web Server and the jumpbox, install “nc”

**Test 1:**\
Nc from Web Server to Database on tcp/3306(should be successful)
```
[ec2-user ~]$ nc -v -z 10.10.15.60 3306
```
<br>  


**Test 2:**\
Nc from Jump Box to Database on tcp/3306(Should Fail)
```
[ec2-user ~]$ nc -v -z 10.10.15.60 3306
```
<br>  


## Screenshot Deliverables for Part 1:

### <ins>Wordpress Site and Admin Page</ins>
<img src="https://github.com/Zacham17/my-tech-journal/assets/70924115/1b76016e-23bb-4e5f-b411-779ac6c72494" width="400">

***

### <ins>Successful netcat to Database Server on tcp/3306 from Web Server</ins>
<img src="https://github.com/Zacham17/my-tech-journal/assets/70924115/ea0a110d-36d1-47ae-af85-f25518325105" width="400">

***

### <ins>Unsuccessful netcat to Database server on tcp/3306 from Jumpbox</ins>
<img src="https://github.com/Zacham17/my-tech-journal/assets/70924115/e3f760c7-0afe-40bb-9483-526a88b5c106" width="400">

***

### <ins>Successful SSH from Jumpbox to Database</ins>
<img src="https://github.com/Zacham17/my-tech-journal/assets/70924115/127750d7-411d-4c98-b85c-ad284cc46219" width="400">

***

### <ins>Unsuccessful SSH from Web Server to Database</ins>
<img src="https://github.com/Zacham17/my-tech-journal/assets/70924115/3afbb696-edd1-4f34-b908-2df5e4a83dcb" width="400">

***

### <ins>Web Security Group Information</ins>
<img src="https://github.com/Zacham17/my-tech-journal/assets/70924115/00371d9f-79b4-4d66-b972-d2d2e2a82cc7" width="400">

***

### <ins>Database Security Group Information</ins>
<img src="https://github.com/Zacham17/my-tech-journal/assets/70924115/ecb4394a-a409-44fc-8124-a38c6145291f" width="400">

***


### <ins>Jumpbox Security Group Information</ins>
<img src="https://github.com/Zacham17/my-tech-journal/assets/70924115/9266439c-19f0-4a71-9cc7-c95f3048d07c" width="400">


***


# Part 2 - Incorporating CloudWatch and CloudTrail
Part two of this project involves setting up cloudwatch and cloudtrail to monitor and audit what is happening in the AWS environment.


## Configure Cloudwatch:

### <ins>Instance Metrics Configuration:</ins>

**Step 1:**\
Go to the EC2 Console
<br>  

**Step 2:**\
Navigate to the instances page in the left navigation pane.
<br>  

### <ins>**Web and Database Instances:**</ins>
For each instance:
- Check the box for the instance
- Click Actions > Monitor and Troubleshoot > Manage detailed monitoring
- Click “Enable” Under detailed monitoring
<br>  

### <ins>**Jumpbox Instance:**</ins>
No actions are needed 
<br>  

### <ins>**Cloudwatch Monitors:**</ins>
**Step 1:**\
Open the cloudwatch console
<br>  

**Step 2:**\
Choose Metrics > All Metrics in the navigation pane.
<br>  

**Step 3:**\
Click the EC2 Namespace in the bottom pane.
<br>  

**Step 4:**\
Choose Per-Instance Metrics in the bottom pane. We will be setting up the monitorization of four metrics. The metrics to be monitored are CPU Utilization, Network Traffic In, Network Traffic Out, and CPU Credit Usage
<br>  

<ins>**CPU Utilization Metrics:**</ins>\
**Step 1:**\
In the search field, enter CPUUtilization and press enter

**Step 2:**\
Check the boxes for all three instances (Web, Jump, and Database)

**Step 3:**\
Above the graph that appears, click the pencil icon to rename the graph, “FinalCPUGraph”, and click apply.

**Step 4:**\
Note: The graphed metrics tab can be used to change the period in which metrics are graphed.

**Step 5:**\
Set the period for Web and Database to 1 Minute.

**Step 6:**\
Click Actions > Attach to Dashboard

**Step 7:**\
Click Create New under the dashboard search bar.

**Step 8:**\
Set the name to “FinalCloudWatchDashboard” and click Create

**Step 9:**\
Click “Add to Dashboard”

**Step 10:**\
Click Save in the top right corner to save the dashboard.
<br>  

<br>  

<ins>**NetworkIn Metrics:**</ins>\
**Step 1:**\
In the search field, enter NetworkIn and press enter

**Step 2:**\
Check the boxes for all three instances (Web, Jump, and Database) for NetworkIn

**Step 3:**\
Above the graph that appears, click the pencil icon to rename the graph, “FinalNetworkInGraph”, and click apply.

**Step 4:**\
Note: The graphed metrics tab can be used to change the period in which metrics are graphed.

**Step 5:**\
Set the period for Web and Database to 1 Minute.

**Step 6:**\
Click Actions > Attach to Dashboard

**Step 7:**\
Select the “FinalCloudWatchDashboard” dashboard

**Step 8:**\
Click “Add to Dashboard”

**Step 9:**\
Click Save in the top right corner to save the dashboard.
<br>

<br>  

<ins>**NetworkOut Metrics:**</ins>\
**Step 1:**\
In the search field, enter NetworkOut and press enter

**Step 2:**\
Check the boxes for all three instances (Web, Jump, and Database) for NetworkOut

**Step 3:**\
Above the graph that appears, click the pencil icon to rename the graph, “FinalNetworkOutGraph”, and click apply.

**Step 4:**\
Note: The graphed metrics tab can be used to change the period in which metrics are graphed.

**Step 5:**\
Set the period for Web and Database to 1 Minute.

**Step 6:**\
Click Actions > Attach to Dashboard

**Step 7:**\
Select the “FinalCloudWatchDashboard” dashboard

**Step 8:**\
Click “Add to Dashboard”

**Step 9:**\
Click Save in the top right corner to save the dashboard.
<br>

<br>  

<ins>**CPUCreditUsage Metrics:**</ins>\
**Step 1:**\
In the search field, enter CPUCreditUsage and press enter

**Step 2:**\
Check the boxes for all three instances (Web, Jump, and Database) for CPUCreditUsage

**Step 3:**\
Above the graph that appears, click the pencil icon to rename the graph, “FinalCPUCreditUsageGraph”, and click apply.

**Step 4:**\
Note: The graphed metrics tab can be used to change the period in which metrics are graphed.

**Step 5:**\
Set the period for Web and Database to 1 Minute.

**Step 6:**\
Click Actions > Attach to Dashboard

**Step 7:**\
Select the “FinalCloudWatchDashboard” dashboard

**Step 8:**\
Click “Add to Dashboard”

**Step 9:**\
Click Save in the top right corner to save the dashboard.
<br>

<br>  

### <ins>Cloudwatch Alerts:</ins>

**Step 1:**\
Go to the EC2 Console
<br>  

**Step 2:**\
Navigate to the instances page in the left navigation pane.
<br>  


**Step 3:**\
For this project, we will configure CloudWatch alarms for the Database instance. The alarms will be for CPU utilization, Network In traffic, Network Out traffic, and CPU Credit Usage. Instructions for each are lister below:\

### <inst>**CPU Alarm:**</ins>
**Step 1:Check the box for the database instance\

**Step 2:** Click Actions > Monitor and Troubleshoot > Manage CloudWatch alarms\

**Step 3:** Choose create an alarm\

**Step 4:** Turn Alarm Notification toggle to off\

**Step 5:** Leave Alarm Action Off\

**Step 6:** Set alarm thresholds:
- Type of data: CPU utilization
- Alarm When: >=
- Percent: 70
- Consecutive Period: 1
- Period: 5 Minutes
- Alert Name: DatabaseCPUUtilizationAlarm
<br>  

### <ins>**NetworkIn Alarm:**<ins>
**Step 1:**Check the box for the database instance\

**Step 2:** Click Actions > Monitor and Troubleshoot > Manage CloudWatch alarms\

**Step 3:** Choose create an alarm\

**Step 4:** Turn Alarm Notification toggle to off\

**Step 5:** Leave Alarm Action Off\

**Step 6:** Set alarm thresholds:
- Type of data: Network in
- Alarm When: >=
- Bytes: 100000
- Consecutive Period: 1
- Period: 5 Minutes
- Alert Name: DatabaseNetworkInAlarm
<br>  

### **NetworkOut Alarm:**
**Step 1:** Check the box for the database instance\

**Step 2:** Click Actions > Monitor and Troubleshoot > Manage CloudWatch alarms\

**Step 3:** Choose create an alarm\

**Step 4:** Turn Alarm Notification toggle to off\

**Step 5:** Leave Alarm Action Off\

**Step 6:** Set alarm thresholds:
- Type of data: Network out
- Alarm When: >=
- Bytes: 100000
- Consecutive Period: 1
- Period: 5 Minutes
- Alert Name: DatabaseNetworkOutAlarm
<br>  

### **CPU Credit Alarm:**
**Step 1:** Check the box for the database instance\

**Step 2:** Click Actions > Monitor and Troubleshoot > Manage CloudWatch alarms\

**Step 3:** Choose create an alarm\

**Step 4:** Turn Alarm Notification toggle to off\

**Step 5:** Leave Alarm Action Off\

**Step 6:** Set alarm thresholds:
- Type of data: CPU credit usage
- Alarm When: >=
- Count: 5
- Consecutive Period: 1
- Period: 5 Minutes
- Alert Name: DatabaseCPUCreditUsageAlarm
<br>  

## Part 2 CloudWatch Screenshots:
### <ins>Cloudwatch Dashboard Screenshot</ins>
<img src="https://github.com/Zacham17/my-tech-journal/assets/70924115/5f1bcb65-c110-4a1d-96f6-18bb236b8e6d" width="400">
<br>  

### <ins>Cloudwatch All Alerts Screenshot</ins>
<img src="https://github.com/Zacham17/my-tech-journal/assets/70924115/38445312-00b6-497e-9997-9ab1c6480268" width="400">
<br>  

### <ins>Cloudwatch CPU Utilization AlertScreenshot</ins>
<img src="https://github.com/Zacham17/my-tech-journal/assets/70924115/142e832a-5071-4212-9a78-ae731c849a3e" width="400">
<br>  

### <ins>Cloudwatch Network In Alert Screenshot</ins>
<img src="https://github.com/Zacham17/my-tech-journal/assets/70924115/f6421575-887f-4f2f-9aa4-ecffac7b5cac" width="400">
<br>  

### <ins>Cloudwatch Network Out Alert Screenshot</ins>
<img src="https://github.com/Zacham17/my-tech-journal/assets/70924115/53eb780c-183c-4a1a-9ac8-185796554c78" width="400">
<br>  

### <ins>Cloudwatch CPU Credit Usage Alert Screenshot</ins>
<img src="https://github.com/Zacham17/my-tech-journal/assets/70924115/ef368a3d-e3bf-4139-ab77-b438c9982295" width="400">
<br>

***

## Configure Cloudtrail:

**Step 1:**\
Go to the Cloudtrail Console
<br>  

**Step 2:**\
On the left pane, click Dashboard.
<br>  

**Step 3:**\
Click “Create Trail” in the Trails pane.
<br>  

**Step 4:**\
Name the trail “FinalManagementInsightTrail”
<br>  

**Step 5:**\
Select the option to Create new S3 Bucket
<br>  

**Step 6:**\
In the dialogue box for trail log and bucket folder, enter “finalbucketforcloudtraillogs”
<br>  

**Step 7:**\
Uncheck the enabled box for Log file SSE-KMS encryption(so we can see the logs).
<br>  

**Step 8:**\
Select New under Customer managed AWS KMS key
<br>  

**Step 9:**\
For the AWS KMS alias, type “SYS360-Final-KMS”
<br>  

**Step 10:**\
Leave Additional settings as default
<br>  

**Step 11:**\
DO NOT Enable Cloudwatch logs
<br>  

**Step 12:**\
Add two tags with the following values
- Tag 1
  - Key: Compliance
  - Value: Auditing
- Tag 2
  - Key: FinalProject
  - Value: Complete
<br>  

**Step 13:**\
Click Next
<br>  

**Step 14:**\
In the Events pane, select Management Events and Insight Events
<br>  

**Step 15:**\
In the Management Events pane, choose Read and Write for API activity
<br>  

**Step 16:**\
In the Insight Events pane, choose API call rate and API error rate under Insight Types
<br>  

**Step 17:**\
Click next
<br>  

**Step 18:**\
Read over the review and edit page and click “Create trail”
<br>  

<ins>**Viewing the Trails:**</ins>\
**Step 1:**\
In the left pane of the cloudtrail console, select Trails
<br>  

**Step 2:**\
Find the FinalManagementInsightTrail trail, and in the S3 Bucket column, select the name of the S3 bucket(finalbucketforcloudtraillogs)
<br>  

**Step 3:**\
To view management logs, click the “Cloudtrail/” object. To view the insight logs, click the “CloudTrail-Insight/” object.
<br>  
> 💡 Logs can be downloaded and viewed using a text editor or JSON formatter.

### <ins>Management Event Logs and Insight explanation:</ins>
The Cloudtrail management logs will show any management events that occurred in AWS. These event include but are not limited to API calls, VPC creations, Subnet creations, and Cloudtrail creations.The Cloudtrail insights report anomolous activity found in logs. If something that isn't normal or expected happens, then this is reported by cloudtrail insights.

## Part 2 CloudTrail Screenshots:

### <ins>**My CloudTrail Trail**:</ins>
<img src="https://github.com/Zacham17/my-tech-journal/assets/70924115/1ca74975-8c89-486a-a243-3b6d94526968" width="400">
<br>


### <ins>**My CloudTrail Logs**:</ins>
The screenshot below shows some of the logs how they appear in AWS:\
<img src="https://github.com/Zacham17/my-tech-journal/assets/70924115/f85952ea-baba-4ba2-961f-434f3902fee3" width="400">
<br>  

The screenshot below shows the contents of a management event log. This log shows the creation of an AWS bucket and related information such as the user, created bucket name, region, and other info. Some of the important information is highlighted:\
<img src="https://github.com/Zacham17/my-tech-journal/assets/70924115/a43b1e8e-ed05-4a65-a612-99bf9de5d108" width="400">
<br>  

### <ins>**Cloudtrail Insights**:</ins>
Since there is no anomalous behavior, there are no cloudtrail insights recorded\
<img src="https://github.com/Zacham17/my-tech-journal/assets/70924115/5b5d45e4-0612-4297-a8dd-596df6d25ab4" width="400">

