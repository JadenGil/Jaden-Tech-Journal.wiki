### Create a New Non-Default VPC

To start this lab off we will be using Amazon VPC so we will want to use the search bar to navigate to VPC and once on the home screen we want to select "Create VPC":

![image](https://github.com/user-attachments/assets/7f360484-143d-4ce2-a592-4a385a554409)

When creating the VPC we want to set the following settings and leave everything else default:

![image](https://github.com/user-attachments/assets/18298461-1f39-4277-9c53-b538763f5a29)

Deliverable 1:

![image](https://github.com/user-attachments/assets/c2be77a6-bf66-48e8-aad3-5206fe26b86e)

***
### View information about your VPC

Now we want to go back to the VPC dashboard and in the side panel select "Your VPCs" and the VPC we created should show up as "Project VPC"

![image](https://github.com/user-attachments/assets/a8f91626-9d79-4be3-9573-553cc6e056c4)

We will want to remember the Name and VPC ID for later so take note!

Then we will want to navigate to "Subnets" in the left panel and we can take a look at our VPCs Subnet that was created

Deliverable 2:

![image](https://github.com/user-attachments/assets/6bb37b4e-859f-4b87-8f38-92da0fbc8e1f)

Now we want to navigate "Internet gateways" and we can take a look at the internet gateway ID that has been attached to our VPC

Deliverable 3:

![image](https://github.com/user-attachments/assets/1e8f68df-d047-4049-94ff-6a6a20393516)

Now we want to navigate to "Route tables" and from here we can select our custom VPC and navigate to the routes tab at the bottom of the screen 

Deliverable 4:

![image](https://github.com/user-attachments/assets/4ec052bd-cc3f-4747-acc0-7bf81ef19397)

***
Notes from lab:

One of the rows in the table is the local route, which enables instances within the VPC to communicate. This route is present in every route table by default, and you can't remove it.

The other row shows the route that the Amazon VPC wizard added to enable traffic destined for the internet (0.0.0.0/0) to flow from the subnet to the internet gateway.
***
### Launch an instance into your VPC

Now we will want to use the search bar to navigate to EC2 and select "Launch instance" on the dashboard and when making the instance we will need to make sure we select the VPC that was just made:

![image](https://github.com/user-attachments/assets/b846a4c0-b751-43c0-9f8a-6fe79d91b87a)

and we want to add the following inbound rules:

![image](https://github.com/user-attachments/assets/d98ee244-03f4-4e8f-afdb-eeb811ec94ca)

We can try and SSH into the instance now but it won't work so we will need to add an elastic IP to the instance

Deliverable 5:

![image](https://github.com/user-attachments/assets/0e4f8065-2e97-49aa-81c3-9d92d66052ca)


***
### Assign an Elastic IP address to your instance

We will first wanna navigate to VPC once again, select Elastic IPs in the nav pane, and select allocate elastic IP address:

![image](https://github.com/user-attachments/assets/2f359301-f165-4f56-939d-30110bba0ddb)

We can just select allocate once on the next page but once that's done we want to select the new elastic IP and go to "Actions" -> Associate Elastic IP:

![image](https://github.com/user-attachments/assets/f1b9fd55-144f-4eae-b4b5-1f6a6161ca30)

Select the proper instance and IP and select associate:

![image](https://github.com/user-attachments/assets/f24bf2e5-755b-49ad-b0e5-530d1525e519)

And now we can access the internet on the instance.

***
### Configure a Web Service and Connect

We will now want to SSH into the instance then we will install and start apache2:

![image](https://github.com/user-attachments/assets/bc237f1d-5557-43f1-93aa-cee8f418be8f)

Deliverable 6:

![image](https://github.com/user-attachments/assets/09303cce-c1e8-42d8-a897-5643f7cfd0d0)
