## Network configurations 

**creating the VPC**

Go to the VPC console and select create VPC. Enter in the following configurations 

![image](https://github.com/antsap01/SYS-360/assets/113813026/4fb00023-64b5-4c16-abf9-d8799b79a8fb)

**Creating public and private subnets**

Go to subnets in the navigation bar and create a public and private subnet: here are the configs for those

Public 

_Name: FinalPubSubnet_

_VPC: FinalVPC_

_IPv4 CIDR: 10.0.1.0/24_

_Availability Zone: us-east-1a_

Private

_Name: FinalPrivSubnet_

_VPC: FinalVPC_

_IPv4 CIDR: 10.0.2.0/24_

_Availability Zone: us-east-1b_

**creating and configuring the internet gateway**

Go to internet gateways in the navigation bar and enter the nametag FinalIGW and click create internet gateway

After this select the newly selected IGW and click actions>attach VPC. 

add the VPC created from earlier 

![image](https://github.com/antsap01/SYS-360/assets/113813026/11153bbb-ee9e-4a92-ad11-6bb496ba37a9)

**creating route tables**

Go to the navigation bar and select and create route tables named FinalPubRouteTable and FinalPrivRouteTable

from here go to each of the route tables and attach the corresponding subnets to them. 

To do this select the subnet and go to subnet associations and click edit. Select the corresponding subnets

![image](https://github.com/antsap01/SYS-360/assets/113813026/7e74e925-6338-4912-99c8-534e37b4485e)

After this is done, go to the public route table and edit the route. make the destination 0.0.0.0 and the target the IGW 

![image](https://github.com/antsap01/SYS-360/assets/113813026/12b7bf73-3066-4967-9b0f-b49806c751ee)

**Allocate Elastic IP address**

Go to elastic IP and allocate IP Elastic IP address

![image](https://github.com/antsap01/SYS-360/assets/113813026/ebd83e94-62d6-4af7-b304-4cbc36b57172)

## Creating EC2 instances 

Create three EC2 instances, EC2-jump, EC2-MySql, EC2-Web

The EC2-jump and EC2-Web are placed in the public subnets and EC2-MySql is placed in the private subnet. 

## Create Security Group 

Security Groups:

**Public Subnet**

HTTP allowed from Internet only to EC2-Web

SSH allowed from Internet only to EC2-Jumpbox

**Private Subnet**

SSH only allowed from EC2-Jumpbox to EC2-MySQL

**NAT-Gateway Instance**

Go to VPC and create NAT-Gateway 

fill in the prompts as seen in the screenshot 

![image](https://github.com/antsap01/SYS-360/assets/113813026/d8b12775-9f6e-413f-8b3b-16c03c7fc4d5)

when this is created, go to your private routing table and add a route to the NAT instance to the internet 

![image](https://github.com/antsap01/SYS-360/assets/113813026/535877aa-464b-43f9-bf6b-9818e47b7970)

## Configure EC2-Web and EC2-MySQL as a LAMP Stack

**Install the apache webserver**

First run this command on both instances 

_sudo yum install httpd_

after this start and then enable the apache service. Run these commands 

_sudo systemctl start httpd_

_sudo systemctl enable httpd.service_

*Installing mariadb server**

To do this we need to find what version of mariadb is available to download, to do this run this: 

![image](https://github.com/antsap01/SYS-360/assets/113813026/28072936-37a0-4f10-b36b-7ff1a7a42adc)

Inside the red box is the version we want to install: run _sudo yum install -y mariadb105-server_

Start and enable the service by running: 

_sudo systemctl start mariadb_

_sudo systemctl enable mariadb.service_

**install php**

Run this command

_sudo yum install php php-mysql_

then restart httpd 

sudo systemctl restart httpd.service

## Configure MySQL on EC2-MYSQL

run these commands to configure MySQl database

![image](https://github.com/antsap01/SYS-360/assets/113813026/d8baedf8-ade1-4132-993a-02a749010d80)


## Install wordpress and configure it on EC2-web

first run _sudo yum install php-gd_

restart httpd 

next grab the lastest version of wordpress from the web. Do this by running this command 

![image](https://github.com/antsap01/SYS-360/assets/113813026/c4ee6ba7-dcf6-4f98-a7b3-a64cbe9fa622)

extract the files from the zip file using this command: _tar xzvf latest.tar.gz_

run this command to transfer wordpress files to the apache root directory 

_sudo rsync -avP ~/wordpress/ /var/www/html/_ 

next run these two command that make a directory and grant privileges to the apache user and group 

![image](https://github.com/antsap01/SYS-360/assets/113813026/a05e21a0-d6f3-4922-9459-dc728bfffff1)

go into /var/www/html and then run this command 

_cp wp-config-sample.php wp-config.php_

add the database, data user, password, and the address to the MySQl server inside wp-config.php






