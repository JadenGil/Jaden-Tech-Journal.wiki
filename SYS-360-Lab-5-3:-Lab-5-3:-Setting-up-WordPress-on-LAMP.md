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

