### Access the Elastic Beanstalk environment:

To get started search for "Elastic Beanstalk" in the search bar and select it. The main page should look like this:

![image](https://github.com/user-attachments/assets/3c299b4f-a259-4100-b1eb-9d39731fc9d0)

Click on the environment name and you'll be taken to the dashboard:

![image](https://github.com/user-attachments/assets/6637fc5c-602e-4a66-8264-92ece98eb2eb)

Click on the domain link and you'll be taking to a 404 error page:

![image](https://github.com/user-attachments/assets/dfaa27c4-b2d1-4306-a641-fec3d7f71998)

![image](https://github.com/user-attachments/assets/1a8efd59-d79f-41c3-a359-755ef516e327)

***
### Deploy a sample application to Elastic Beanstalk

Use this link to download the sample app for the lab: https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/samples/tomcat.zip

And on the dashboard select "Upload and deploy" 

![image](https://github.com/user-attachments/assets/a9477eae-c176-4285-9db8-c0bf47af33a7)

Then add the file and deploy:

![image](https://github.com/user-attachments/assets/98a79211-f95d-4e2e-aa85-28fead082f2a)

Then we can select the domain link once the deployment is done and we will get this page:

![image](https://github.com/user-attachments/assets/c44e2e48-6985-4bfe-b3a9-e952f617ca66)

Then back on the dashboard, we will want to select configuration:

![image](https://github.com/user-attachments/assets/dd04aa93-47d9-4eb3-a03e-39e6c37c84a9)

Then in the network and database panel select edit:

![image](https://github.com/user-attachments/assets/b91f1362-1570-4735-9893-19db6bdc95a6)

***
Note from lab:

In the Networking, database, and tags row, choose Edit.

Note that you could easily enable a database to this environment if you wanted to: you only need to set a few basic configurations and choose Apply. (However, for the purposes of this activity, you do not need to add a database.)

Choose Cancel at the bottom of the screen.
***

Now we want to select monitoring:

![image](https://github.com/user-attachments/assets/a0a39250-de60-4ea3-b424-f536629e7a84)

Browse through the charts to see the kinds of information that are available to you.

***
### Explore the AWS resources that support your application:

Now we want to go to the search bar and navigate to EC2 and choose instances. You will see the two following instances:

![image](https://github.com/user-attachments/assets/79ba2ab4-c336-49df-9812-979e4a53fa42)

***
Note from lab:

If you want to continue exploring the Amazon EC2 service resources that were created by Elastic Beanstalk, feel free to explore them. You will find:

A security group with port 80 open

A load balancer that both instances belong to

An Auto Scaling group that runs from two to six instances, depending on the network load

 Though Elastic Beanstalk created these resources for you, you still have access to them.
***

![image](https://github.com/user-attachments/assets/6836e773-db11-491f-ad64-b260552eb2cb)


