To start this lab there are some prerequisites that were discussed here:

* [[SYS-360 Lab 3-1]]

So making sure that this lab is completed first is crucial.

Make sure that AWS CLI is installed and looks like this:

![aws](https://github.com/user-attachments/assets/03ac0560-a34d-45cc-a802-6e85bd0fa3fb)

We will then have to make sure that we get the updated AWS console details:

![image](https://github.com/user-attachments/assets/f525ba2d-3c3a-4128-806b-66dbadea2b08)

The credentials file should look something like this:

![image](https://github.com/user-attachments/assets/9981af73-2897-44d7-ae27-12dc4a0c348a)

Now like in the previous lab we can get a Linux and windows instance running through AWS CLI

***

Deliverable 1:

![image](https://github.com/user-attachments/assets/d639a809-d0a4-4765-97b7-67cd014ec186)

Deliverable 2:

![image](https://github.com/user-attachments/assets/027e319d-6d39-421c-ba28-47ef90344b10)

Deliverable 3:

![image](https://github.com/user-attachments/assets/11b8898c-62e3-4bda-af4b-c0d3ec4a0ff4)

***

To connect to the Windows instance using RDP we need to do the following: 

Go to the windows instance and copy the public IP address of the instance.

In the instance menu select "actions" -> "Get Windows Password"

Then go to the key pair .pem file that we downloaded earlier and paste the entire contents into the description and select "decrypt password"

Make sure the password and IP are written down and open RDP.

In RDP enter the public IP into the "computer" section and use the username "Administrator" with the password we got earlier and you will have access!

Deliverable 4:

![image](https://github.com/user-attachments/assets/9a7f0eff-826d-495d-b91f-d19378b16b72)

Terminated:

![image](https://github.com/user-attachments/assets/488b4e2c-c771-4517-b281-1f25781ea33a)
