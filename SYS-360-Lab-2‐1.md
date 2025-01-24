For this lab we will need to briefly reference 

* [[SYS-360 Lab 1-1]]

and

* [[SYS-360 Lab 1-2]] 

To get things back up. Once we're back into EC2, we must create a new instance. For this lab the instance should have the following setting selected:

![image](https://github.com/user-attachments/assets/d39f0d9c-3376-46a1-8169-ced56c02b299)

The instance type should be the following:

![image](https://github.com/user-attachments/assets/66da78fb-ad59-412d-b634-0af44e1a1a29)

Moving forward we can use the key pair we created In Lab 1-2

**Don't select Proceed without a key pair. If you launch your instance without a key pair, then you can't connect to it.**

The rest of the settings will be default and we can now launch the instance.

Now that the instance is launched we will want to view our instances and click on the instance ID:

![image](https://github.com/user-attachments/assets/eb78d433-53c5-4913-b8c6-e16eab899e82)

In the Security details, we can see that the setup wizard already made and selected a security group. we can use this security group, or we can select the security group that we created when getting set up using the following steps:

![image](https://github.com/user-attachments/assets/6bed1fed-c0c9-43e4-b231-c0e67fe981cb)

After this, we will want to go back to the list of instances.

From the canvas page:

On the Instances screen, you can view the status of the launch. It takes a short time for an instance to launch. When you launch an instance, its initial state is pending. After the instance starts, its state changes to running and it receives a public DNS name. (If the Public DNS (IPv4) column is hidden, choose Show/Hide Columns (the gear-shaped icon) in the top right corner of the page and then select Public DNS (IPv4).

![image](https://github.com/user-attachments/assets/e262ec8f-d6b6-4e5d-9640-4563fb8153a7)

Deliverable 1:

![image](https://github.com/user-attachments/assets/592bb8a6-4ff4-4cb7-971f-2133514a431f)

***
### Connecting to the instance:

Make sure that the keypairs are properly set along with the security groups!

More info in

* [[SYS-360 Lab 1-2]]

Deliverable 2:

![image](https://github.com/user-attachments/assets/226d7ff6-7c81-407b-983c-6e35d44645de)

***
### Cleaning the instance

Terminate instances:

![image](https://github.com/user-attachments/assets/bb2256f7-fb9f-4f11-a3dc-98683716315f)

Deliverable 3:

![image](https://github.com/user-attachments/assets/f5d736ee-2750-46db-8723-443182e2d383)