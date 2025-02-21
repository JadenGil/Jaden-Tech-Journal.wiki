### Creating a symmetric Key:

NOTE FROM LAB: Symmetric keys never leave AWS KMS unencrypted. The key that you create will be a 256-bit secret key.

NOTE FROM LAB: Key administrators are users or roles that will manage access to the encryption key. You are currently logged in to the console with the voclabs role. This user role is displayed in the upper-right corner of the console, to the left of the AWS Region.

NOTE FROM LAB: Key users are the users or roles that can use the key to encrypt and decrypt data.

Deliverable 1:

![image](https://github.com/user-attachments/assets/01466911-5d1e-4a92-a745-252fc28ee5b2)

***
### Storing an encrypted object in an S3 bucket:

NOTE: In the Default encryption section of the image bucket, you will notice that the setting is currently enabled. New objects stored in the bucket are automatically encrypted when this setting is enabled. This setting is enabled by default.

When uploading the image to the bucket the Server-side encryption settings should be the following:

![image](https://github.com/user-attachments/assets/fa7817a6-9733-40a9-8680-a756c6ba25c4)

Deliverable 2:


https://github.com/user-attachments/assets/b928a883-9ad5-43a3-a64b-c9fa04d2c0e4


