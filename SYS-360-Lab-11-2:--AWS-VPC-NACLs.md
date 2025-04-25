### Setup Apache on your Public Instance:

SSH into the public instance made in lab 10 and install apache with `sudo yum install httpd`

Once installed make a test page with some info pertaining to the class in `/var/www/html/index.html` and add `Listen 8080` in `/etc/httpd/conf/httpd.conf`:

![image](https://github.com/user-attachments/assets/eee8a1b2-9e0e-4483-b847-08a533ef0089)

Then start HTTPD

The status page should look like this:

![image](https://github.com/user-attachments/assets/db20360c-c892-4408-8d71-7b89f20b99bf)

***
### Jump Box/Bastion SSH:

We will need a second instance made exactly the same as our first public instance, but this one will not have Apache running on it. We also need to ensure that LampKey.pem is transferred over to that instance and can SSH into our other Public and Private instances.

Once the jumpbox has been created, and we've scp'd the private key over we should be able to SSH into both the web server and the private box:

![image](https://github.com/user-attachments/assets/863b00cc-e5eb-457f-a29b-bbfadd5891e2)

***
### Security Groups Update

We will now need to access the security groups for each of the boxes and edit the settings.

Public Web Server should follow these settings:

![image](https://github.com/user-attachments/assets/4e127580-f505-42c5-b755-74808a8b2f33)

Public Jump Box should follow these settings:

Inbound:

![image](https://github.com/user-attachments/assets/403beebb-7d73-4747-aad9-c909ab697520)

Outbound:

![image](https://github.com/user-attachments/assets/6269c6c8-003f-4805-a6de-dc08107c764c)

And finally Private should follow these settings:

Inbound:

![image](https://github.com/user-attachments/assets/a7be6f20-3a82-442a-aa94-42cd4a056ca3)

Outbound:

![image](https://github.com/user-attachments/assets/f9a7fd98-b0e0-4344-ad76-babc55e8a992)

With those changes we should now be able to access the webpage we made on the workstation browser and through curling on the other boxes.

Deliverable 1:

Port 80

![image](https://github.com/user-attachments/assets/6ca0c251-4e99-4b17-a714-f09840579517)

Port 8080

![image](https://github.com/user-attachments/assets/d321da19-2ca5-43db-a454-c13ab040c8a8)

Deliverable 2:

![image](https://github.com/user-attachments/assets/3a8467af-d92d-452a-9895-18db06e97b08)

Now, still on the private box run `nc cosmosweb.champlain.edu 21` and it will open an FTP

Deviverable 3:

![image](https://github.com/user-attachments/assets/b23de300-b380-48c3-9805-d8774adbcfed)

***
### NACLs

For the public ACL we want to change the inbound and outbound rules to the following:

Inbound

![image](https://github.com/user-attachments/assets/3430087d-8b08-4df0-b9f1-a3957ed08d70)

Outbound:

![image](https://github.com/user-attachments/assets/7f8c9141-110e-46ab-a116-53c0d87f5469)

Now when we try to use port 8080 to access the website on our workstation, it will deny access

Deliverable 4:

![image](https://github.com/user-attachments/assets/85f9780d-5f2c-4793-a5e2-899003391a6b)

But our private instance will still be able to curl 8080

Deliverable 5:

![image](https://github.com/user-attachments/assets/ab7b4a23-229a-423d-bfc7-fbb794c65065)

We now need to update the private ACL so it can only get SSH from the jump box and so it will no longer allow FTP.

Deliverable 6:

![image](https://github.com/user-attachments/assets/1c606e1f-1c2d-4124-9ac0-0d9bbd31521a)

Deliverable 7

![image](https://github.com/user-attachments/assets/dd7f2cf4-9bb6-460a-b35c-ac8c43193721)

Deliverable 8:

![image](https://github.com/user-attachments/assets/2225a76e-b4fc-494c-bd53-c3687a276740)
