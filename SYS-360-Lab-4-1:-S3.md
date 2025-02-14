### Creating a bucket:

To create a bucket we will need to use the search bar to find "S3". The home page will look like this:

![image](https://github.com/user-attachments/assets/a8c5647a-d38f-4700-abb1-6c3d8d47e1b4)

On that page, we will want to select "Create bucket". Give the bucket a name but leave the rest of the settings default:

![image](https://github.com/user-attachments/assets/c0f8a278-7131-4820-9d74-d893036085f4)

With that, select "create bucket" at the bottom of the page.

Now we can select our bucket and upload a file

Deliverable 1:

![image](https://github.com/user-attachments/assets/890d9420-355a-411e-bae5-016c5f297f4b)

***
### Create a Customer Managed Key in KMS:

Now we can go back to the AWS homepage and search for "Key Management Service" The home screen will look like this:

![image](https://github.com/user-attachments/assets/d4ec0557-545f-4800-9174-c410073ef164)

From there we can select "Create Key" and follow the steps in these screenshots:

![image](https://github.com/user-attachments/assets/d292312d-83a8-479c-8106-b8e20aff88b3)

Make sure to name the key with an alias!

![image](https://github.com/user-attachments/assets/78dc38a7-076c-4c26-a9b9-e5fe07a390c8)

![image](https://github.com/user-attachments/assets/1cf79186-6506-4f2c-bcde-05bc6d7f77e5)

Deliverable 2:

![image](https://github.com/user-attachments/assets/3b3413b5-ec1d-4ee1-99f6-6041e3d4dbae)

***
### Using native S3 SSE to protect a file in S3 Bucket:

Now we want to go back to the S3 page and then we want to click "upload" on our bucket from here we will upload a new file and then we want to expand the "properties" tab:

![image](https://github.com/user-attachments/assets/9985c9b6-88b6-4a8d-95ac-338f671e7176)

We want to keep the storage class set as "Standard" but it is important to note the features of the other storage classes:

![image](https://github.com/user-attachments/assets/64e9f10b-e069-4c49-992a-050362786355)

Then we want to scroll down to the Server-side encryption section and select the following settings:

![image](https://github.com/user-attachments/assets/10ce0b6f-dee0-43c3-bd70-2084cb7f3c3a)

Then we can scroll down and select "upload"

Deliverable 3:

![image](https://github.com/user-attachments/assets/a9e3e591-ff73-475c-a496-165aa1da6789)

***
### Use native AWS KMS SSE to protect a file in S3 Bucket:

To do this we will follow almost the exact same steps we did in the instructions above but this time when making the server-side encryption we will use the following highlighted settings:

![image](https://github.com/user-attachments/assets/50e4978a-1ae6-4f68-95a9-7a773a5620cb)

When choosing the key make sure it's the one that was most recently made!

Deliverable 4:

![image](https://github.com/user-attachments/assets/06c273c5-d27c-4f8b-8f6c-05497a69a8d8)