To set the static IP use "cd /etc/netplan/" and then "sudo nano 00-installer-config.yaml"

Edit the file to look like this:

![yaml](https://user-images.githubusercontent.com/90208715/218511145-ac82687d-50d2-498e-ac79-145a0860714c.png)


then run "netplan apply" to set the static IP

to change cloud.cfg to save the hostname use "cd /etc/cloud/" then "sudo nano cloud.cgf" and change "save hostname" from false to trua and then run "sudo hostnamectl set-hostname docker01-jaden"

![hostname](https://user-images.githubusercontent.com/90208715/218512938-9b474a14-0c4f-4fa4-84d0-0dc94c146929.png)


