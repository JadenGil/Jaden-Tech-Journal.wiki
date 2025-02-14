This is the second part to this lab:

* [[SYS-360 Lab 4-1: S3]]

Make sure that this lab is completed before continuing!

***
### Downloading OpenSSL:

We will start the second part of this lab by downloading OpenSSL, which is linked on the assignment's Canvas page.

Once downloaded we want to extract the file. Once extracted the contents should look like this:

![image](https://github.com/user-attachments/assets/df158953-a8d8-4f3d-abc8-b48066951d62)

Then we will open a command prompt and navigate to the openssl bin folder and run the highlighted command:

![image](https://github.com/user-attachments/assets/66ae1a0d-422e-4ecf-801b-be0849f1a88c)

`.\openssl enc -aes-128-cbc -k secret -P`

Once we run the command we want to take a **secure** note of the keys that are displayed

***
### Copying a file from your computer to S3 bucket using Server-Side Encryption w/ Client key:

Like in previous labs we will want to update our credentials file by getting the credentials from the AWS learner lab CLI:

![image](https://github.com/user-attachments/assets/b8fbaa83-bb88-48c8-8dec-786803e0d1b4)

Then in a new CMD instance, we want to run the following highlighted command 

Deliverable 1:

![keyy](https://github.com/user-attachments/assets/b2db6f26-cb48-4291-a18f-016bf097c291)

With that, you will be able to see the new text file in the bucket:

![image](https://github.com/user-attachments/assets/abb3bdd7-0682-4fc8-8e16-78e3f2dd93aa)

We can do the reverse and bring a copy over to the host machine from the bucket by using the command in the screen shot

Deliverable 2:

![image](https://github.com/user-attachments/assets/0b2391a2-f987-4da6-af62-ea7cbf7f7202)

You can see the file in the directory you executed the command in:

![image](https://github.com/user-attachments/assets/adcb03ad-0e2b-43cc-9889-e61e29e64f8e)

