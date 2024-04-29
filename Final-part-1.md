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

To do this select the subent and go to subnet associations and click edit. Select the corresponding subnets

![image](https://github.com/antsap01/SYS-360/assets/113813026/7e74e925-6338-4912-99c8-534e37b4485e)



