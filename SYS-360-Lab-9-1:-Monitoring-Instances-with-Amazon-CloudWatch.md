### Enable Detailed Monitoring:

To start things off we will want to go into EC2 through the learner lab and navigate to the instances tab:

![image](https://github.com/user-attachments/assets/31ad770d-5424-4dc8-a9c1-e82f0f3f2ba1)

Then we will want to select our instance and go to actions --> Monitor and Troubleshoot --> Manage detailed monitoring:

![image](https://github.com/user-attachments/assets/313d34d2-fa06-455e-8693-0857544aea1b)

Then check enable and select confirm:

![image](https://github.com/user-attachments/assets/8c03a18e-f6fc-46c1-95d6-8ce3d5f65946)

***
Note from lab: Basic Monitoring (5 minute metrics)  for EC2 in CLoudWatch is free. Detailed Monitoring for EC2 in CloudWatch can cost money if you have multiple instances and operations.
***

### Use CloudWatch to determine the maximum CPU utilization of a specific EC2 instance:

Once we have done that we want to navigate to CloudWatch and then in the sidebar select Metrics then All metrics:

![image](https://github.com/user-attachments/assets/30113633-db9d-4830-901f-f15be9cb2f13)

Then select EC2:

![image](https://github.com/user-attachments/assets/94b5b87f-e5f7-42ea-85ac-13e52dadde23)

Then select Per-instance metrics:

![image](https://github.com/user-attachments/assets/9e4e8be1-45a7-4de3-b1e1-f21407a73382)

Then in the search bar enter "CPUUtilization" and you should be presented with one instance:

![image](https://github.com/user-attachments/assets/1eeac34b-75f5-492b-b715-687a1b3ca2dd)

Then we will want to make the following changes:

![image](https://github.com/user-attachments/assets/b73bde63-9831-41c1-be7f-fb9a7cc2c2cd)

Deliverable 1:

![image](https://github.com/user-attachments/assets/48ec78ed-029f-45fc-a790-8d437c7c34c9)

***
### CloudWatch Graphs in EC2 Console:

The we want to return to the EC2 Console, Select the Instance, Click on the Monitoring Tab

![image](https://github.com/user-attachments/assets/4fc9d6b1-224a-4047-9fb4-c0ac4c9a0434)

***
### Generating Alarms in CoudWatch:

Then we want to add the following inbound rule to our security group:

![image](https://github.com/user-attachments/assets/2c47e635-f615-4c42-93fb-81227f1c8411)

We then want to select the following in the actions menu:

![image](https://github.com/user-attachments/assets/0a40063a-dc98-49c2-941f-856564b5066d)

Under the alarms tab, we just want to toggle off the following options:

![image](https://github.com/user-attachments/assets/79bca822-d2d1-421a-ab33-92ab7736710b)

Alarm thresholds settings should look like this:

![image](https://github.com/user-attachments/assets/fa8567f0-f01f-4488-819d-3a22e2734bb3)

Then create and start a ping to the public IP of the instance with -T at the end of the command and wait for the alarm:

![image](https://github.com/user-attachments/assets/dc059239-7e30-4687-87fa-5f522dca2b6d)

Then we can see the alarm in CloudWatch:

![image](https://github.com/user-attachments/assets/f6b52a04-71ae-4f1e-9d2d-6b81e9ba9ca5)

***
### Turn off Detailed Monitoring

All we want to do here is uncheck "Enable" in the detailed monitoring tab:

![image](https://github.com/user-attachments/assets/ff0719b2-7a87-4a97-bfca-9f70a6416a12)
