In this project, I completed the following objectives:
- Configured and Networked the following systems:
  - db01(MariaDB Database)
  - db02(MariaDB Database)
  - db03(MariaDB Database)
- Configured MariaDB on db01, db02, and db03
- Configured the database servers as a galera cluster

The next portion of this page will cover each system and the setup and configuration involved for this project.

# db01 Configuration
This sections will outline the setup configuration for db01.

### Network Information:
- IP : 10.0.5.201/24
- Default Gateway : 10.0.5.1
- Name Server: 10.0.5.1

### Network Configuration with Netplan:
Netplan can be used to configure the network on db01. The file ```/etc/netplan/00-installer-config.yaml``` contains the network configuration. The configuration used for db01 is shown below:<br>
![image](https://github.com/Zacham17/my-tech-journal/assets/70924115/e68fe1cb-9152-447f-b786-a77dfa630027)

The commands ```sudo netplan try``` and ```sudo netplan apply``` can be used to apply the configuration.


# db02 Configuration
This sections will outline the setup configuration for db02.

### Network Information:
- IP : 10.0.5.202/24
- Default Gateway : 10.0.5.1
- Name Server: 10.0.5.1

### Network Configuration with Netplan:
Netplan can be used to configure the network on db01. The file ```/etc/netplan/00-installer-config.yaml``` contains the network configuration. The configuration used for db02 is shown below:<br>
![image](https://github.com/Zacham17/my-tech-journal/assets/70924115/5d0c81c7-6620-4274-86ed-9ae2d73e4682)


The commands ```sudo netplan try``` and ```sudo netplan apply``` can be used to apply the configuration.


# db03 Configuration
This sections will outline the setup configuration for db03.

### Network Information:
- IP : 10.0.5.203/24
- Default Gateway : 10.0.5.1
- Name Server: 10.0.5.1

### Network Configuration with Netplan:
Netplan can be used to configure the network on db03. The file ```/etc/netplan/00-installer-config.yaml``` contains the network configuration. The configuration used for db03 is shown below:<br>
![image](https://github.com/Zacham17/my-tech-journal/assets/70924115/e59ed15e-ee8b-4d37-92c0-b4f3b1cc8d9b0)


The commands ```sudo netplan try``` and ```sudo netplan apply``` can be used to apply the configuration.

# MariaDB and Galera Cluster Configuration:
The following section will describe how to install and configure mariaDB and galera on each database system. Note that the primary node must be fully configured first. In this scenario, db01 is the primary node.

## db01 Configuration
- Before installing mariadb or galera, run the command ```sudo apt update``` to make sure packages are up to date.
- To install MariaDB, use the command ```sudo apt install mariadb-server```
- Install galera using ```sudo apt install galera-4```
<br>
Now galera needs to be configured to be used with the database servers. There are two files that need to be edited. The first file is ```/etc/mysql/mariadb.conf.d/60-galera.conf```
<br>
The portion of the 60-galera.conf file for db01 that needs to be changed can be seen below:
![image](https://github.com/Zacham17/my-tech-journal/assets/70924115/03ef53a9-c89c-4429-92d5-950a28d485a4)

Additionally, the file ```/etc/mysql/mariadb.conf.d/50-server.cnf ``` needs to be edited for the bind address to be 0.0.0.0. The screenshot below shows this.
![image](https://github.com/Zacham17/my-tech-journal/assets/70924115/9e724c70-fab2-42c6-aa29-1717bd894271)

Once the configurations have been set on db01, stop the mariadb service using ```sudo systemctl stop mariadb```

Now run the command ```galera_new_cluster``` to start a cluster. Now its time to set up the other database nodes.

## db02 and db03 MariaDB and Galera Node Configuration

On both db02 and db03, run the commands, ```sudo apt update``` and ```sudo apt install mariadb-server```. Then run ```sudo apt install galera-4``` to install galera.

Both the ```/etc/mysql/mariadb.conf.d/60-galera.conf``` and ```/etc/mysql/mariadb.conf.d/50-server.cnf ``` file need to be edited on each server. The configurations are the same as for db01 with slight differences per database server. In the 60-galera.conf file, wsrep_node_name and wsrep_node_address are specific to the database server. 

Once configurations are set, run the command ```systemctl restart mariadb```

## Cluster 
Now that the nodes have been set up, mariadb can be started on db01, using ```sudo systemctl restart mariadb```

To test redundancy across the databases, I ran the command ```sudo mariadb_secure_installation```. The test is sucessful if the created root user and password are active on all database servers. Below are the options I used with the command.
```
Current User Password: None
Unix : no
Set root password: yes
Remove Anonymous Users: yes
Disallow Root Login Remotely: no
Remove Test Database: yes
Reload Privileges table: yes
```
After executing the command, I was able to login to the database as the root user on all three databases, confirming synchronization and redundancy.

## HAProxy Configuration:
The HAProxy servers can be used for load balancing over the database servers. The /etc/haproxy/haproxy.cfg file needs to be updated.
The additions on HA01 are below:<br>
![image](https://github.com/Zacham17/my-tech-journal/assets/70924115/9e9df578-a6b2-43c5-9fa5-88817ffde851)


The additions on HA02 are below:<br>
![image](https://github.com/Zacham17/my-tech-journal/assets/70924115/767f1c5a-95fb-4343-bc60-4cc16d0e08fc)



# TO BE CONTINUED...
This page will be further populated in the future. Content will include
- Web Application Installation and Configuration
- Demonstration of Redundancy and Load Balancing Across Systems