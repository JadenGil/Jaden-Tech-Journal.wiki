# Initial setup:

Before attempting to install a database on any of the new machines it's important to do a few things first.

Make sure that all the network adapters are "LAN" or the machines wont be able to properly get a connection. 

Just like the 2 HAProxy VMs we will be using "netplan" in order to give these machines internet.

This is what my config files look like:

![image](https://github.com/user-attachments/assets/3412d329-3d41-4f1b-9237-883698bbd603)

The addresses on each are 5.201, 5.202, and 5.203 and after running `sudo netplan apply` they're able to connect to the internet.

***
# Downloading MariaDB:

Guide I followed:

https://www.digitalocean.com/community/tutorials/how-to-install-mariadb-on-ubuntu-20-04


To start enter the following on all 3 machines:

```
sudo apt update
sudo apt install mariadb-server mariadb-client -y
sudo mysql_secure_installation
sudo apt install galera-4
```

(You should probably do one machine at a time to ensure everything is properly set up)

Once those commands are entered you'll be prompted to answer a handful of questions. You can safely say yes to all of them but I'd read them to make sure you know what you're agreeing to.

Make sure to do this on all 3 machines.

***
# Setting Up Galera:

Guides used:


