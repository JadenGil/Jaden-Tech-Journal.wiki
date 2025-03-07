### Acquire a Sub-Domain to use for your server (using DuckDNS):

To start things off let's record the public IP from the instance that we created in the last lab:

![image](https://github.com/user-attachments/assets/8aee7ea7-a79d-473c-996f-6aa371428605)

Then go to duckdns.org, login, and add a domain:

![image](https://github.com/user-attachments/assets/583dff3d-a285-44b8-a00d-d7ac674ea2eb)

Then in a new powershell instance nslookup the new domain:

![image](https://github.com/user-attachments/assets/716e81cd-39ef-4d38-9f30-ddac90ab6519)

***
### Use Certbot to acquire a certificate for your server

Back in the ssh instance that we connected to in the last lab we will want to install certbot using `sudo wget -r --no-parent -A 'epel-release-*.rpm' https://archives.fedoraproject.org/pub/archive/epel/7/x86_64/Packages/e/` followed by `sudo rpm -Uvh archives.fedoraproject.org/pub/archive/epel/7/x86_64/Packages/e/epel-release-*.rpm`

Then we want to enable it using `sudo yum-config-manager --enable epel*` and confirm that it's enabled using `sudo yum repolist all`

![image](https://github.com/user-attachments/assets/86af41f1-1b0e-4194-91ff-c88b92780e1f)

Then we want to edit the file `/etc/httpd/conf/httpd.conf` and add the following information underneath the `listen 80` part:

![image](https://github.com/user-attachments/assets/4a416079-2480-4340-b583-43c9c35813fd)

Then we will save the file and install the certbot dependencies using `sudo yum install -y certbot python2-certbot-apache` and we will run certbot with `sudo certbot` You will be asked several questions once certbot is run. Select "Y" for the first "Y" or "N" is fine for the second and leave the third blank and you will get the following output:

![image](https://github.com/user-attachments/assets/4d01f610-7795-4376-ba35-5a8093645276)


Deliverable:

![image](https://github.com/user-attachments/assets/3e1bb758-ca88-4d70-836d-2210a7698764)
