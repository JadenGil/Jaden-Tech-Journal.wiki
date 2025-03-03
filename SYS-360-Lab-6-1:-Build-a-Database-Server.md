### Create a Security Group for the RDS DB Instance

In the search bar search for VPC and once on the VPC homepage select "Security Groups" and "Create Security Group" 

The security group should have the following settings:

![image](https://github.com/user-attachments/assets/1c3ec31a-0968-47fb-8a0a-168b6f3633d0)

***
### Create a DB Subnet Group

Now we can go back to the search bar and search for RDS once there select "Subnet Groups" on the side bar and then "Create DB subnet group"

The subnet group settings should be:

![image](https://github.com/user-attachments/assets/e6c2fcb6-6b59-4445-a72a-07f4c15c8c1a)

With that created we can now select "Databases" from the sidebar and then select "Create database"

Select MySQL as the engine:

![image](https://github.com/user-attachments/assets/9338399d-715e-4e98-a7c9-0a641070637f)

Dev/Test as the template:

![image](https://github.com/user-attachments/assets/23fe065c-919c-4ead-9749-ff44afa87544)

Under Availability and durability choose Multi-AZ DB instance:

![image](https://github.com/user-attachments/assets/cf50c736-3972-408a-91c7-a94953058292)

The settings should be the following:

![image](https://github.com/user-attachments/assets/5354f379-e93d-4c88-af37-9bd5a09e669a)

Instance settings:

![image](https://github.com/user-attachments/assets/c8ea16ba-3907-41e8-b31a-d3154b427653)

Storage Settings:

![image](https://github.com/user-attachments/assets/e16cdef8-4102-48fe-bc4b-7a4fee3b7392)

Connectivity Settings:

![image](https://github.com/user-attachments/assets/9c3dff60-3554-4437-9d44-260c2920f98f)

Monitoring settings:

![image](https://github.com/user-attachments/assets/7101cb22-317f-4ec4-9560-ef2b634f6518)

Additional Config Settings:

https://github.com/user-attachments/assets/de565f21-807b-49d1-a198-254ade407ee7

With all that done we will wait 4 minutes for it to finish:

![image](https://github.com/user-attachments/assets/71d7db91-7581-4e80-bc3b-39f4f526b85e)

Once done you will see this:

![image](https://github.com/user-attachments/assets/5c23cf3b-2ecd-4829-90f4-9e8ccd674e67)

And you will want to paste the enpoint info

***
### Interact with Your Database

To discover the WebServer IP address, choose the "i" AWS Details drop down menu above these instructions. Copy the IP address value and paste into a new tab:

![image](https://github.com/user-attachments/assets/038ebff8-028b-4bc6-89b0-3d3d9182bd59)

On this page select "RDS" and enter the following information:

![image](https://github.com/user-attachments/assets/171087a6-cc00-4aba-be73-055cd70e4b69)

Then select "Submit"

You will then see the following:

![image](https://github.com/user-attachments/assets/1c42aec2-1b46-47ce-ac45-68982eac2e27)

Test things out by editing and removing the contacts

Deliverable:

![image](https://github.com/user-attachments/assets/95a15739-ccc9-4c0a-b45c-f722e94a7d51)

