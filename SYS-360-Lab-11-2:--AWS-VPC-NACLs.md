### Setup Apache on your Public Instance:

SSH into the public instance made in lab 10 and install apache with `sudo yum install httpd`

Once installed make a test page with some info pertaining to the class in `/var/www/html/index.html` and add `Listen 8080` in `/etc/httpd/conf/httpd.conf`:

![image](https://github.com/user-attachments/assets/eee8a1b2-9e0e-4483-b847-08a533ef0089)

Then start HTTPD

***
### Jump Box/Bastion SSH:

We will need a second instance made exactly the same as our first public instance, but this one will not have Apache running on it. We also need to ensure that LampKey.pem is transferred over to that instance and can SSH into our other Public and Private instances.
