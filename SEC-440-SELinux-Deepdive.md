# Getting Started:

In Web01 I had some things to do before getting the lab fully underway.

To start I cleared out the `/var/www/html` directory so I had a clean start. I used `rm -rf mediakwiki/` to force remove the MediaWiki dir from the directory and used `rm` to remove any other files.

Aside from clearing the directory I also had to use `nano /etc/httpd/conf/httpd.conf` to change the main directory in the file from `/var/httpd/conf/mediawiki` to `/var/httpd/conf/`

After all that, I went back into `/var/httpd/conf/` and made a new index file using `index.html` and made this for the web page:

![image](https://github.com/user-attachments/assets/d6b2acac-6999-4901-94c8-0fa8d699e409)

Deliverable 1:

![image](https://github.com/user-attachments/assets/236d174a-29f1-426d-9c52-4d4bab7e83de)

***
# SELinux Packages:

To get started here I began by installing the SELinux utils and other important features using the following command:

![image](https://github.com/user-attachments/assets/7cda4aa5-08e5-4def-a989-2c9161785a32)

Adding Users:

I added the users regularuser, switcheduser, guestuser, and restricteduser on web01 using the following commands:

![image](https://github.com/user-attachments/assets/d090f78d-5ab4-40b9-83d0-550a24575a9f)

Deliverable 2:

This is  the process for sshd on SELinux

![image](https://github.com/user-attachments/assets/8153d2fb-a78d-4267-8a79-3c37f34e7f3f))


Deliverable 3:


Deliverable 4:

![image](https://github.com/user-attachments/assets/fc11eeb3-224d-4dce-a58d-b23332acd3de)


Deliverable 5:


