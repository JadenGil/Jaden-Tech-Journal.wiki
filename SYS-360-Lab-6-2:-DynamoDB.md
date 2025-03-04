### Create a Table

To start things off we want to search for DynamoDB in the search bar and once on the home screen we want to go to the dashboard:

![image](https://github.com/user-attachments/assets/f6944c20-2391-42a7-a2d2-3d7212a89045)

Then we want to select "Create Table":

![image](https://github.com/user-attachments/assets/480e5b68-c8ad-4645-a2a6-a003c0ebc5f1)

Enter the following and leave the default settings:

![image](https://github.com/user-attachments/assets/7af3376e-329e-48bf-b59f-dc4f6b8c16b7)

***
### Write Data to the Table

Once the table is successfully created we want to select the music table, then "Explore Items", then "Create item" and follow the steps taken in the screenshots:

![image](https://github.com/user-attachments/assets/58926fd2-ad4f-4ace-b645-40b0b705229f)

Then repeat 6 more times:

![image](https://github.com/user-attachments/assets/dab0dbfe-8505-43fa-a070-4f4504424be2)

***
### Query Data

![image](https://github.com/user-attachments/assets/0209665b-21fa-42b3-a1dc-a0158f179f00)

***
### Create a Global Secondary Index

On the navigation pane select "Tables" and select "Music" then select "Indexes" and "Create table":

![image](https://github.com/user-attachments/assets/170bf89f-a0f7-42ed-9500-adc1c4f93738)

Enter the following and leave the settings default and create the index:

![image](https://github.com/user-attachments/assets/b56549bc-7aba-4bfe-b7be-1b4ffaa285a3)

You can now query the index (Mine let me query it but for some reason, it brought back no data EVEN THOUGH it exists I tried recreating the index and adding a new artist but nothing worked):

![image](https://github.com/user-attachments/assets/6f82aeb6-c224-4fa2-bcfd-3faf2d5636f8)

Import from S3 Bucket and query:

![image](https://github.com/user-attachments/assets/1a76c298-bf7b-4d2b-be9b-635bcf48186f)

***
### Troubleshooting Import

Go to CloudWatch and check the logs:

![image](https://github.com/user-attachments/assets/487cdd83-712d-4a35-9ad0-b9af4bebef83)

Once you have all your screenshots - delete your 2 Tables from DynamoDB - and your S3 Bucket
