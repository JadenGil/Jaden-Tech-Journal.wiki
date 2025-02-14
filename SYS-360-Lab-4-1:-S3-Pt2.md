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

