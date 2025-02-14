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

Then we will navigate to `/var/www/html` and in here we will download the latest version of phpMyAdmin:

![image](https://github.com/user-attachments/assets/2224982a-1ebf-4d2a-8d74-051513a67551)

Then we will make a directory for phpMyAdmin and un-tar the phpMyAdmin file we downloaded into the new directory using `mkdir phpMyAdmin && tar -xvzf phpMyAdmin-latest-all-languages.tar.gz -C phpMyAdmin --strip-components 1`

If all was done correctly it should all look like this:

![image](https://github.com/user-attachments/assets/de3c09bc-ad72-4a7c-9fc3-2f435fe015d8)

Then we will remove the tar file with `rm phpMyAdmin-latest-all-languages.tar.gz`

Then we should double check that MariaDB is still running:

![image](https://github.com/user-attachments/assets/1053570e-7702-422a-b83c-0095ba40d8b0)

Now if we navigate to `public-dns/phpMyAdmin` we will be presented with a login page and we can log in with the root user we made earlier

Deliverable 2:

![image](https://github.com/user-attachments/assets/eb298895-5f29-4036-bf25-14477c8bfa0d)

