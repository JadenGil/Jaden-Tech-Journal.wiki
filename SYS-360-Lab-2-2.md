# Getting Started:

At this point, we should be fairly familiar with how to launch an instance and how to connect to the machine via command line so I'm not going to re-explain the process here but there is more info on the in these labs:

* [[SYS-360 Lab 1-1]]
* [[SYS-360 Lab 1-2]]

***
### Installing and configuring apache:

The instance is running a Centos distro so I will be utilizing this guide to configure apache on the machine:

https://www.digitalocean.com/community/tutorials/how-to-install-the-apache-web-server-on-centos-7

Follow the guide till httpd is installed (skip the firewall section) and start httpd:

![image](https://github.com/user-attachments/assets/30db31c6-c798-43d0-863e-4cba7cce4ea1)

Then we can navigate to the public IP address:

Deliverable 1:

![image](https://github.com/user-attachments/assets/93d455dc-b904-4924-bdad-342dda327e76)

***
### Create a custom home page:

This is the basic HTML code I used to make the homepage:

![image](https://github.com/user-attachments/assets/bae10e21-11d5-4423-9917-a261ee8542c8)

Deliverable 2:

![image](https://github.com/user-attachments/assets/964f0b2c-691b-4ce5-a72e-07a040f8b0cb)

***
### Create a new user:

Created a new user with the following commands:

![image](https://github.com/user-attachments/assets/9ad8185e-95ab-4db2-b098-31cbdbfee82b)

Update the ssh config file `sudo nano /etc/ssh/sshd_config` to allow for password authentication:

![image](https://github.com/user-attachments/assets/4bfdbac9-eebb-4516-ba73-dd37576e4798)

Restart SSH `sudo systemctl restart sshd` and now you can log in without root permissions

Deliverable 3:

![image](https://github.com/user-attachments/assets/a6062c39-bea0-4f02-b25d-8fdd10d26589)

Now we can terminate the machine

Deliverable 4:

![image](https://github.com/user-attachments/assets/502b1e14-abf7-4032-b684-49fd33009d8e)