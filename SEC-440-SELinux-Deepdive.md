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

![image](https://github.com/user-attachments/assets/ff8c75a8-262c-4290-b8c8-2f4afb19d7ca)

Deliverable 4:

![image](https://github.com/user-attachments/assets/fc11eeb3-224d-4dce-a58d-b23332acd3de)

Deliverable 5:

to copy the contents of /etc/redhat-releases I used the command `cat /etc/redhat-releases >> /var/www/html/index.html` the version reflected is 8.6 and from what I can tell the command pastes exactly what is in the given file to the index file and it is displayed as normal text on the webpage.

When I look at the index.html file this is what it looks like:

![image](https://github.com/user-attachments/assets/c70405b2-0268-4b19-9eda-8550849e38a9)

This suggests that all that is happening is a simple copy-paste from the file and nothing more

Using my sudo user "Jaden" I made the file userhost.txt and moved it into `/var/www/html`

![image](https://github.com/user-attachments/assets/74f0a28f-58cc-4d58-8e53-7a267975f6ea)

And when I navigate to that page on the `10.0.5.100` website it says I don't have permissions

![image](https://github.com/user-attachments/assets/7c7e0551-d6d0-4597-acff-8840abd2768c)

Deliverable 6a:

The file type on `userhost.txt` is `user_home_t` which is not the correct file type that should be used in a web directory.

![image](https://github.com/user-attachments/assets/57908495-e0ff-4b7a-963e-90290f08031a)

Deliverable 6b:

When moving the file `userhost.txt` the SELinux context stays the same as it was before the file was moved. So since it was originally made in my home directory it has the context of `user_home_t` after moving it into `/var/www/html`

Deliverable 7:

This change was made using the command `sudo restorecon -v /var/www/html/userhost.txt` followed by `sudo chcon -t httpd_sys_content_t /var/www/html/userhost.txt`

![image](https://github.com/user-attachments/assets/4cd0a7c6-329e-462c-a4b0-024ca805a1ea)

***
# Enabling user directories for apache:

To start I checked the books by using the commands `sudo getsebool httpd_enable_homedirs` `sudo getsebool httpd_read_user_content`

They should both be off at the moment so to turn them on I used the following commands `sudo setsebool -P httpd_enable_homedirs on` `sudo setsebool -P httpd_read_user_content on`

In the file highlighted in the photo make sure the circled content is uncommented (It should be by default but it's better to check)

![image](https://github.com/user-attachments/assets/c707d5e8-5aac-4d00-a3eb-e9888e2c74a5)

Make the dir `public_html` I made it using the command `mkdir /home/Jaden/public_html`

Running the commands `chmod 755 /home/Jaden` and `chmod 755 /home/Jaden/public_html` will ensure that the correct permissions are set.

Running `sudo semanage fcontext -a -t httpd_user_content_t "/home/*/public_html(/.*)?"` is used to modify the SELinux file context configuration.

![image](https://github.com/user-attachments/assets/b8683e49-7fa5-49c5-ac91-aa85cf9b72fe)

Follow this command with `sudo restorecon -Rv /home/*/public_html`

Finally enter the command `sudo chcon -R -t httpd_user_content_t /home/*/public_html` and `systemctl restart httpd`

And the directory will be read on the website

Deliverable 8:

![image](https://github.com/user-attachments/assets/f39aeb73-dcaa-4467-9e3c-caaeb9256860)

***
# Changing to SSH port 2222

To start this section go into sshd_config file using `sudo vi /etc/ssh/sshd_config` and uncomment and change the port as shown in the picture:

![image](https://github.com/user-attachments/assets/960dc59c-8807-479b-ad5f-b01ea9daf9fb)

Check and update the ssh port using `sudo semanage port -l | grep ssh` and `sudo semanage port -a -t ssh_port_t -p tcp 2222`

![image](https://github.com/user-attachments/assets/195bd231-5441-4524-9a02-d86bf3db2fbb)

Update the firewall to allow port 2222:

![image](https://github.com/user-attachments/assets/b55e01a0-6c35-4980-bfe6-d3e8ac48384f)

Deliverable 9:

![image](https://github.com/user-attachments/assets/9671fcab-3458-44eb-a23d-a969a04da558)

***
# Preventing SU:

Deliverable 10:

![image](https://github.com/user-attachments/assets/a6571970-178d-4715-a211-98753be2915f)


***
# Removing Guest EXE privs:



![image](https://github.com/user-attachments/assets/aa4bc6d7-9262-4b45-83d9-0642990e7586)


Deliverable 11:

![image](https://github.com/user-attachments/assets/bf98f813-b2c4-4802-89f8-24de64ffcb10)


***
# Deliverable 12:

![image](https://github.com/user-attachments/assets/0a141c20-dd60-453e-a161-bba90e236155)
