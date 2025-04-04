### Making a VPC From Scratch

To get started we will want to navigate to the VPC dashboard and select "Create VPC" the settings should be the following:

![image](https://github.com/user-attachments/assets/baeaae8a-a2aa-4913-ab3a-5fb7751a2a35)

Now we will want to navigate to "Subnets" and create a new subnet and the settings for the new subnet should be the following:

![image](https://github.com/user-attachments/assets/45133a38-52c8-49d3-8e25-7237cbc385f6)

We will also want to make a private subnet with these settings:

![image](https://github.com/user-attachments/assets/a527ecd3-8a62-49e9-aa9b-ccd7eb9a988b)

We now want to make a new Internet gateway with the name "IGW" 

![image](https://github.com/user-attachments/assets/5ea774a5-eb51-4789-b30a-ff0363051554)

We now want to attach it to our VPC

![image](https://github.com/user-attachments/assets/6661c9e2-77b5-48ed-acdf-74e1315e6091)

Now we will go to route tables and create a new route table using these settings:

![image](https://github.com/user-attachments/assets/693bb1af-e15f-4ef3-a646-c08131b16376)

We also want to make a private one with these settings:

![image](https://github.com/user-attachments/assets/d643886d-bd68-480a-b0ab-166c164f01f1)

For the PublicRouteTable we want to edit the associations to the following:

![image](https://github.com/user-attachments/assets/2a7ff364-d1a2-4b89-816a-87922c7fb4bc)

For the PrivateRouteTable we want to add the following associations:

![image](https://github.com/user-attachments/assets/3b58e339-fc51-4a22-8029-f3a8c731a587)

Click the following to edit the routes for PublicRouteTable:

![image](https://github.com/user-attachments/assets/a93d8c06-a613-44d3-aa14-c092f7b74cca)

And we then want to make add this route:

![image](https://github.com/user-attachments/assets/c238481a-f29a-4f17-ba19-62c5df8a6f35)

The routes tab will now look like this:

![image](https://github.com/user-attachments/assets/39c41245-4415-4e56-8ed4-49671bb059bb)

We now want to make 2 EC2 instances one with the public subnet and one with the private.

Public instance net settings:

![image](https://github.com/user-attachments/assets/f1aaf2ec-fef9-405a-bce0-772037356615)

Private instance net settings:

![image](https://github.com/user-attachments/assets/7c982776-804b-48bb-91dd-30a409c68a50)

Deliverable 1:

![image](https://github.com/user-attachments/assets/43b52b9e-4289-4ecc-8f8f-f9f86895df27)

Deliverable 2 (private):

![image](https://github.com/user-attachments/assets/2b4ddf05-6e4a-4d1f-a68d-9931d234326c)
