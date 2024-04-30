## Configuring detailed and basic cloud watch monitoring on EC2-instances 

Select a instance (EC2-web, MYSQL, and Jumpbox) Then go to actions > monitor and troubleshoot > manage detailed monitoring 

open the cloud watch console and then go to metrics > all metrics 

click on the EC2 namespace and then click Per-Instance Metrics 

In here search for a metric, here is an example for EC2-web 

![image](https://github.com/antsap01/SYS-360/assets/113813026/e7b86f67-7a8c-48e5-b420-66c2ffdd313b)

## Configure CloudTrail for AWS auditing

Go to the cloudtrail console and click create trail and enter desired name for the trail 

Select Create new s3 bucket

disable SSE-KMS encryption 

leave additional settings the default

in the tags section add this: 

![image](https://github.com/antsap01/SYS-360/assets/113813026/7310cd7f-1560-42a5-8417-9b3f179a47d5)

Hit next and configure Management Events and Insight events: 

Hit next and create trail 

Go to trails in the dashboard and select your trail. it should look like this 

![image](https://github.com/antsap01/SYS-360/assets/113813026/2bb72e09-e3e4-4122-a640-2ab751d14a31)












