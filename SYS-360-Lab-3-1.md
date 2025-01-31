To get things started here we will have to install the latest version of AWS CLI which we can do by downloading the installer from this website:

https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html 

Deliverable 1:

![image](https://github.com/user-attachments/assets/5f4b92cc-18ea-4c2a-9900-b461c65639ea)

***
### Config AWS CLI

To configure AWS CLI we will need a valid access key, secret access key, and session token. We can get these by checking the AWS info in the sandbox environment:

![image](https://github.com/user-attachments/assets/41805398-80a6-4d02-9690-56f942f7d020)

Then we will copy the info from the gray box in the sandbox to:

%USERPROFILE%\.aws\credentials

If this folder doesn't exist run "aws configure" in the command line

The credential file will look something like this when all is set and done:

![image](https://github.com/user-attachments/assets/de328e7e-1dc5-4e74-ae55-472a2bbb022d)

***
### Running instance from CMD

To run an AWS instance from CMD we will need to gather some information first. We will need to make a Key pair and a security group just like haw we have in the previous labs and we will also need to get an AMI instance ID.

Once we have gathered all of that information we can go into CMD and run the highlighted command

Deliverable 2:

![image](https://github.com/user-attachments/assets/c77d7b0e-c448-4f73-877f-31c529b547e8)

***
### Connecting to the instance

We will need a public IP and DNS to connect to the instance. To get these we will need to run the command `aws ec2 describe-instances`

The output should look like this:

![image](https://github.com/user-attachments/assets/f1ba8d93-13ad-4f3f-aee9-a4644f9fe49b)

Then we can SSH the same way we have before but instead of EC2@publicIP it'll be ubuntu@publicIP

Deliverable 3:

![image](https://github.com/user-attachments/assets/6b74cf89-355d-48a1-ac31-6811b097d089)

And now we can terminate our instance

Deliverable 4:

![image](https://github.com/user-attachments/assets/15f2288b-3e8a-4612-906a-815651b8fe7b)


