### Deliverable 1:
![image](https://github.com/JadenGil/Jaden-Tech-Journal/assets/90208715/d92d2c8d-124a-4bd9-a7e0-d18a25638781)

***
### Deliverable 2:
![image](https://github.com/JadenGil/Jaden-Tech-Journal/assets/90208715/83b3b45b-85f3-44c2-b41a-df6db7f31279)

***
### Deliverable 3
![image](https://github.com/JadenGil/Jaden-Tech-Journal/assets/90208715/ed0d3eba-07c6-4d4b-9745-0bc60672b5b5)

***
### Deliverable 4

Ubuntu uses the timezone set during the installation process. However, you can change the timezone using the `timedatectl` command.

`sudo timedatectl set-timezone <desired_timezone>`

You can make sure that the clock is synced with the proper time source using the network time protocol.

`sudo apt-get install ntp`

`sudo systemctl enable ntp`

`sudo systemctl start ntp`

By default, Ubuntu logs include timestamps. However, you can enhance the logging capabilities by customizing log formats or using log management tools like rsyslog or syslog-ng like we did in this lab. These tools offer options to customize log formats and include additional metadata like hostname, severity level, etc.

Similar steps can be taken in Rocky Linux

