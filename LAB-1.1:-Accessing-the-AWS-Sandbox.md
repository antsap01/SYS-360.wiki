## Accessing the AWS sandbox. 

To do this you simply go into the AWS canvas page and scroll down to the bottom to access the sandbox module. Once this is done click start lab

![image](https://github.com/antsap01/SYS-360/assets/113813026/7e61f48f-f9d9-49c8-b0f4-d2b101c1bd89)

After this is done you can play around with the sandbox. 

## Creating an EC2 Instance and SSHing into it

To start go into the Sandbox and click the _AWS_ Button that looks like this: 

![image](https://github.com/antsap01/SYS-360/assets/113813026/b0dd951f-2833-40ea-8e7a-7118d9cd06f6)

here you will be able to see the console home. Here you can look up EC2 and create and instance. Once all the settings are configured launch the instance. 

After you launch the instance we can now ssh into the EC2 instance. To start this we need to download a key pair. To do this go back into the sandbox and click _details > show_ and then click Download PEM. This will download into your downloads folder. 

Once this is done open up a powershell window and type the following command. _ssh -i "labsuser.pem" ec2-user@ec2-3-88-139-46.compute-1.amazonaws.com_

if everything was setup correctly you should be able to SSH into the EC2 instance. 
