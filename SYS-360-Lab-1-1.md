The first thing that is needed for this lab is to register for the AWS canvas and you'll be brought to the homepage:

![image](https://github.com/user-attachments/assets/08bde74a-6121-4316-92f3-444aa758ab52)

Then you'll need to scroll down to the bottom of the page and access the sandbox:

![image](https://github.com/user-attachments/assets/443de112-1202-4ff3-8d84-ddd73ec71953)

Once in the sanbox you'll be presented with a terminal and this is where the lab will truly begin.

Deliverable 1: output from `aws sts get-caller-identity` from terminal

![image](https://github.com/user-attachments/assets/5d1d34a3-d03a-4bfd-8d9d-0b209aadb4c7)

Deliverable 2:

![image](https://github.com/user-attachments/assets/3e5a7126-6ce6-4cdf-9f8d-e4f82f7287a0)

Now we need to search "EC2" and access the EC2 dashboard:

![image](https://github.com/user-attachments/assets/b28e48fc-d314-4410-8072-951994015941)

Then we will click on "instances" from the side menu and then select "Launch instances":

![image](https://github.com/user-attachments/assets/e2c5408b-6b3c-4f6e-a8f4-16d25dba950f)

We will name it with my own name and we'll need to make sure it has the following settings:

Settings: Amazon Linux, t2.micro free tier, Default key pair (vockey), and create new Security group that allows Inbound SSH for anywhere.

It'll take a moment to initialize but once it's done you'll see the instance running in the console

Deliverable 3:

![image](https://github.com/user-attachments/assets/5bd1dcca-66c1-46eb-b016-3005a9ca70d8)

To access the instance we will want to go to the workbench from the start and select Details -> show -> and download the PEM file. 

We then want to open a powershell and navigate to where the .pem file is located:

![image](https://github.com/user-attachments/assets/9aab7b5d-031a-48d9-a923-9e0ce8cfad1e)

The instructions will say we need to use chmod but since we're using windows that is not necessary.

Back in EC2 we will need to copy the public IP address from the machine we want to connect to (make sure the instance is checked)

![image](https://github.com/user-attachments/assets/4bc0ae79-0f69-4650-9dcb-827eca092325)

Then in powershell we need to enter the following command `ssh -i <filename>.pem ec2-user@<public-ip-address>`

once that is done you'll have access to the instance

Deliverable 4:

![image](https://github.com/user-attachments/assets/cf749f70-38d6-4d95-9a0b-6418b7e5cb68)






