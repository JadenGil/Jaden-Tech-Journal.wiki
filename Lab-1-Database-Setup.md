# Installing MySQL (MariaDB)

For this lab, I am using a Kali Linux machine rather than an Ubuntu Machine so I will be installing MariaDB rather than MySQL.

Installing MariaDB:

Use the following commands to install mariadb

```
sudo apt update
sudo apt install mariadb-server
sudo systemctl status mariadb
sudo systemctl start mariadb
sudo mysql -u root -p
```

![image](https://github.com/user-attachments/assets/59989f53-be60-4ef9-9f46-6d6f2a9f8000)

In /etc/mysql/mariadb.conf.d/50-server.cnf we can make the following adjustments:

![image](https://github.com/user-attachments/assets/36a3c434-708e-47a6-aace-c0fc1882fc6f)

And to apply these changes run `sudo systemctl restart MariaDB`

In /etc/mysql/debian.cnf we can find the default configs:

![image](https://github.com/user-attachments/assets/3e8c9f7e-79bb-41a8-92df-29ad2470eb60)

We can use the following to log into MariaDB:

![image](https://github.com/user-attachments/assets/c6162bf9-673b-4a94-b9f2-b4dbf242a288)

With the `USE` command in MariaDB, you can select what database you wanna use.

![use](https://github.com/user-attachments/assets/42801289-6927-4c71-973b-ad7a6584aa03)

And with the `SHOW DATABASES` command you can see all of the databases:

![image](https://github.com/user-attachments/assets/8dde209d-c84c-41e0-bdc6-dd8be48631a2)

Now I'll be making a database called "registration" using the command `CREATE DATABASE` followed by the name of the database you want to make:

![image](https://github.com/user-attachments/assets/7a17c0f7-979d-46f3-9a5e-79f5d94a28b7)

And we can change into it at anytime

We can make a table with some data in it with the commands in the screenshot bellow:

![image](https://github.com/user-attachments/assets/d4b463ad-b7fa-49a5-98d9-9261cd8966aa)

And we can insert some dummy data into the table that we made with the commands shown in this screenshot:

Deliverable 1:

![image](https://github.com/user-attachments/assets/ce5cf739-8292-473f-96f0-0df4b71a97d2)
