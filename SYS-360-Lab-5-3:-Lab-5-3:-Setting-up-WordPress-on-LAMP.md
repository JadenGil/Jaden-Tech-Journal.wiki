Before doing this lab make sure this lab is completed first since this is part 3 of 3:

* [[SYS-360 Lab 5-2: LAMP Stack in AWS - Part 2]]

*** Installing WordPress:

Install Wordpress using `wget https://wordpress.org/latest.tar.gz`: 

![image](https://github.com/user-attachments/assets/a31a1fea-f25c-4d72-a789-a69915dd1d4d)

Then un-tar it with `tar -xzf latest.tar.gz`:

![image](https://github.com/user-attachments/assets/86179001-cc6d-466c-87e4-4a32c269bef8)

Make sure that mariadb is running:

![active!](https://github.com/user-attachments/assets/93dd5035-f259-4ec0-95c6-1b3b39cad200)

Now we want to log into the database:

![image](https://github.com/user-attachments/assets/62c3b6c3-c74d-4721-a12e-61b66269958c)

Then we will want to make a new user:

![image](https://github.com/user-attachments/assets/dc897177-ac75-42f4-9c78-c634acdc8700)

Then we will make the Wordpress database and grant all privileges to User1:

![image](https://github.com/user-attachments/assets/d0b10692-3195-4b77-9db3-f0f3c759e9a7)

Run `FLUSH PRIVILEGES;` afterwards too!!

Then we can exit Mariadb client.

***
### Create and Edit the wp-config.php File:

Copy the Wordpress sample file using `cp wordpress/wp-config-sample.php wordpress/wp-config.php`

Then use `nano wordpress/wp-config.php` to edit the following:

![image](https://github.com/user-attachments/assets/8419a447-3e7b-46f4-ba78-de755e1f3dfa))

Then in the section highlighted in the screenshot copy and paste the salts from the page https://api.wordpress.org/secret-key/1.1/salt/: 

![image](https://github.com/user-attachments/assets/64ecf252-8837-40a6-b01e-ec0ca9e3c1fb)

Then we can save the file and exit

***
### Installing your WordPress Files Under the Apache Document Root:

Copy the contents of the Wordpress directory using `cp -r wordpress/* /var/www/html/`

Then we will edit httpd.conf by using `sudo nano /etc/httpd/conf/httpd.conf`

Then find the highlighted section of the file and allow override all:

![image](https://github.com/user-attachments/assets/f68aedea-1cca-40db-83e2-fc7e5843ebf8)

Then exit and save the file

***
### Install the PHP graphics drawing library on Amazon Linux 2:

To do this run `sudo yum install php-gd` and once installed verify the install with `sudo yum list installed | grep php` it should look like this:

![image](https://github.com/user-attachments/assets/07fbed1b-cd4b-4e08-a35b-80bb1cf71b10)

Now we will want to grant the proper privileges to the proper directories if not done already:

![image](https://github.com/user-attachments/assets/d972f28e-fae9-465f-b509-1e8961f01e7e)

Then restart httpd.

***
### Running the WordPress Installation Script with Amazon Linux 2:

We want to make sure that all of our database programs run at startup so we can use `sudo systemctl enable httpd && sudo systemctl enable mariadb` to enable that.

Then make sure that mariadb is still running:

![image](https://github.com/user-attachments/assets/471bc9e1-0293-4fe6-a2c4-85cc04160bbb)

Same with httpd:

![image](https://github.com/user-attachments/assets/19856f41-73c5-47e9-8d2c-996965894aa9)

***
### Deliverables:

Deliverable 1:

![image](https://github.com/user-attachments/assets/6f6b8b52-1953-4d01-b689-dd92392ad632)

http://18.234.204.207/wp-admin/