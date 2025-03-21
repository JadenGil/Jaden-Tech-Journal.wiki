This lab was done by Jaden Gilmond and Sam Vaudo

### Creating an IAM Role:

Navigate to IAM and then select Roles and Create Role:

![image](https://github.com/user-attachments/assets/01efe495-1b51-4e33-812c-a531b3dd8775)

We want to use AWS service for the Trusted entity type and EC2 as the Use Case:

![image](https://github.com/user-attachments/assets/528fea6d-b07c-4ae9-90db-eec6a9b97185)

Then on the next page we want to set the following permissions:

![image](https://github.com/user-attachments/assets/4a5313d3-49fa-41e8-b170-1d6ede0c7435)

Then we want to set the name and description to the following:

![image](https://github.com/user-attachments/assets/6aa8fbaa-6c64-4685-a871-e519cc1d6b0f)

***
### Launch a Windows 2k22 Server-Base Instance

Then we want to launch a free tier instance with default settings:

![image](https://github.com/user-attachments/assets/eaa8b582-7fc2-43bb-a746-151aa46d3b32)

***
Note from lab: Make sure you have access to your AWS Key as you will need it to decrypt the Administrator password for RDP. In other words, create a new key and keep it!.
***
### Attach the IAM Role your created to Instance:

With our instance made we want to select our instance and select Actions --> Security --> Modify IAM Role

![image](https://github.com/user-attachments/assets/03199241-3d11-4994-8df5-71ef6f24ae6c)

And on the IAM role page select the following:

![image](https://github.com/user-attachments/assets/7cd818d5-355e-4811-8d79-4c3a5c3d76bd)

