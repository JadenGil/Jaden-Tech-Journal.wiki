This lab is a continuation of the following:

* [[SYS-360 Lab 5-1: LAMP Stack in AWS - Part 1]]

Complete that lab if not done so already!

***
### Securing the Database Server:

We will first want to start the Mariadb server by running `sudo systemctl start mariadb`. 

Then we will run the secure installation with `sudo mysql_secure_installation` and say yes to every question. **MAKE SURE THE PASSWORD IS SECURE**:

![image](https://github.com/user-attachments/assets/10ba88a3-21f2-48b3-80ac-edf7848a6dca)

Then we will enable mariadb with `sudo systemctl enable mariadb`

Deliverable 1:

![image](https://github.com/user-attachments/assets/a2d871ac-62da-4616-bf28-5b4ef19d0bef)

***
### Installing phpMyAdmin:

First, we want to install php-mbstring:

![image](https://github.com/user-attachments/assets/77d15187-0900-43e4-8999-88afe36389c3)

Then restart httpd with `sudo systemctl restart httpd`

Then restart php-fpm with `sudo systemctl restart php-fpm`

Then we will navigate to `/var/www/html`

