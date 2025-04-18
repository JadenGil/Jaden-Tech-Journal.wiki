### Setting up NAT Gateway Instance:

To start setting up a NAT Gateway instance we will want to navigate to the VPC dashboard and then select "NAT gateways" from the side menu and from there we can select "Create NAT gateway":

![image](https://github.com/user-attachments/assets/acbdddbc-2a13-48a8-a723-b4ac62ff25c6)

The gateway should be made with the settings seen in the screenshot. The Subnet is the public subnet made in lab 10 and we want it to allocate it's own IP:

![image](https://github.com/user-attachments/assets/0fb0f935-150a-40e8-8571-34d5ea620fce)

With that we can create the NAT gateway:

![image](https://github.com/user-attachments/assets/2c53219b-5e51-4463-852b-cb3ad9707a76)

***
### Updating Private Subnet Routing Table to use NAT Gateway:

We now want to navigate to "Route tables", select the PrivateRouteTable, and then from "Routes" select "Edit Routes":

![image](https://github.com/user-attachments/assets/32327d66-fa1b-4236-88f3-26c361ee1a33)

The edits should be the following:

![image](https://github.com/user-attachments/assets/64460deb-8215-4e86-91ad-a7821c85b1c5)

When all is set and done the routes for the Private route table will look like this:

Deliverable 1:

![image](https://github.com/user-attachments/assets/56f6dcd6-f81f-4a1d-9f8e-258442ae0af8)

***
### Validate NAT Instance:

We now want to SSH into the Public instance from last week and from there we want to SSH into the private instance:

![image](https://github.com/user-attachments/assets/8ed85e95-fab5-4346-a663-441ec3439214)

Deliverable 2:

![image](https://github.com/user-attachments/assets/bd22d7ba-e49c-415e-b078-b8feb6063d20)

Deliverable 3:

![image](https://github.com/user-attachments/assets/0fd91815-cefe-41f1-89d8-599f2789d969)

