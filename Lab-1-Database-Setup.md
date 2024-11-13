# Installing MySQL

To install MySQL via command line run `sudo apt-get update` then run `sudo wget https://dev.mysql.com/get/mysql-apt-config_0.8.15-1_all.deb` and finally run `sudo dpkg -i mysql-apt-config_0.8.15-1_all.deb`

I'm running on a kali machine and had to take a different approach to installation.

Once MySQL is downloaded I enabled and started the program with the commands `sudo systemctl enable mysql` and `sudo systemctl start mysql` and then checked the status


![image](https://github.com/user-attachments/assets/77288c59-b1c7-455e-a913-d29b2d12cf88)

You can check the ports with the following command:

![image](https://github.com/user-attachments/assets/290c756f-f46f-4e11-82c8-046221f4229e)

Changing the bind address:

![image](https://github.com/user-attachments/assets/f0279629-5436-4d4a-903c-1e0848f313d2)

