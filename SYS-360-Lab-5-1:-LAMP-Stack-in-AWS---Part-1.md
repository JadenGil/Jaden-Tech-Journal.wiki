### Preparing LAMP server:

To start things off we will make a security group and key pair using the same steps in previous labs

![image](https://github.com/user-attachments/assets/c80e79b4-4bdd-4332-bc14-a9342136900b)

![image](https://github.com/user-attachments/assets/8fa5c6eb-aadb-4cb2-acea-c84d50473b6c)

Then we will create a new instance that must be running Amazon Linux 2 as an AMI:

![image](https://github.com/user-attachments/assets/7c5a740d-1c14-4c4d-9463-c418a7769d44)

Make sure to use the security group and keypair that we just made!

Once the instance is launched we want to SSH into the machine via CMD:

![image](https://github.com/user-attachments/assets/b53cb7a5-ef9d-4442-9296-2626490baf7d)

We want to make sure that everything is up to date so run a quick `sudo yum update -y`

Then we want to Install the lamp-mariadb10.2-php7.2 and php7.2 Amazon Linux Extras repositories which we can do with the command `sudo amazon-linux-extras install -y lamp-mariadb10.2-php7.2 php7.2`

Then we want to install the Apache web server, MariaDB, and PHP software packages with the command `sudo yum install -y httpd mariadb-server`

We can check the versions of these software using `yum info software name`

![image](https://github.com/user-attachments/assets/0e683610-5527-4484-af62-8707bf919a87)

![image](https://github.com/user-attachments/assets/df12910a-94be-48fd-952e-5f860f7e0a06)

Then we want to start and enable httpd:

![image](https://github.com/user-attachments/assets/22d4ab73-58f0-4356-8968-2c12e1e55c0a)

With httpd now enabled and started we can go to the public IP of our LAMP instance and the apache test page should load:

![image](https://github.com/user-attachments/assets/d8f08f8b-5369-4d75-8efb-732ce1207046)

***
### Allowing ec2-user Permissions:

Using the command in this screenshot we can elevate ec2-user to a root user:

![image](https://github.com/user-attachments/assets/5027d10c-30be-4d71-bb36-0e464d589e70)

Then we will exit the SSH session and immediately SSH back in. With that done, you should see that ec2-user is now in the admin group:

![image](https://github.com/user-attachments/assets/88f02bd3-c5c2-419e-94ad-96048c428590)

Now that the user is admin we will want to change ownership of `/var/www`:

![image](https://github.com/user-attachments/assets/c453dcf5-ef5d-4c33-b885-0925f6dcbad2)

![image](https://github.com/user-attachments/assets/483e97f0-b459-49c1-a3d6-9e9421b32277)

With those commands executed  ec2-user and any future members of the Apache group we made can add, delete, and edit files in the Apache document root

Deliverable 1:

![image](https://github.com/user-attachments/assets/58636035-0657-4116-9a4c-221fe21606cd)

***
### Testing the LAMP Server:

In CMD run the command `echo "<?php phpinfo(); ?>" > /var/www/html/phpinfo.php`

![image](https://github.com/user-attachments/assets/45f5664e-3b06-4538-a651-65eb647b7b8f)

Now if we add `/phpinfo.php` to our URL we will be shown the PHP information page

Deliverable 2:

![image](https://github.com/user-attachments/assets/c1e9bb0e-f52e-43b5-bb4d-899985bf012f)

Now we can delete the phpinfo file from the directory:

![image](https://github.com/user-attachments/assets/b0ef9d1f-dc07-453f-b50e-9f6ed07aa950)

![image](https://github.com/user-attachments/assets/b6da5436-dd58-4569-9a0f-b5725690142f)

