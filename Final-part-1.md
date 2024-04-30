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




