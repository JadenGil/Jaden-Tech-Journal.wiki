### Remediating an Incident by Using AWS Config and Lambda

To get started let's navigate to the IAM console. Then go to the roles tab and click on the link for AwsConfigLambdaSGRole:

![image](https://github.com/user-attachments/assets/ff70824a-bfd4-4f99-b085-a25cc219f51d)

Then in the permissions tab click on the link for `awsconfig_lambda_ec2_sg_role_policy` and you will see:

![image](https://github.com/user-attachments/assets/805d87a3-efb7-44e8-88d1-b4a1d47ec210)

***
Note from lab: This is a custom role that was created for you. Later in this lab, you will attach this role to a Lambda function that you will create. This role defines the permissions that the Lambda function will have when it runs. The policy will allow the Lambda function to add or remove inbound rules on Amazon EC2 security groups. The policy will also allow the Lambda function to create and write events to CloudWatch logs.
***

Now we want to go back to roles and select AwsConfigRole's link:

![image](https://github.com/user-attachments/assets/83707d9b-ee7e-4c64-aa71-b485c6340eff)

And under permissions, we want to select the link for S3Access:

![image](https://github.com/user-attachments/assets/b0fcfb96-8f3a-4fca-8a7d-3cb0936f4b33)

***
Note from lab: Currently, this role grants permissions to get the bucket access control lists (ACLs) of Amazon Simple Storage Service (Amazon S3) buckets and upload objects to an S3 bucket if certain conditions are met. These permissions will allow AWS Config to write CloudWatch log files to Amazon S3.
***

Now, back on the original page for AwsConfigRole we want to select Add permissions:

![image](https://github.com/user-attachments/assets/1133b887-d6eb-4ae9-b5ea-bc461f933efe)

We want to select the AWS_ConfigRole policy and select Add permission:

![image](https://github.com/user-attachments/assets/9c3ed4ce-715f-43bb-910a-02d7cce1635b)

Examining the policy, you'll see that the policy grants read-level access

***
### Setting up AWS Config to monitor resources

In the search bar search for "config" and select "Get started":

![image](https://github.com/user-attachments/assets/eb37ad59-da55-4132-8505-a455853df1d2)

Recording method settings:

![image](https://github.com/user-attachments/assets/01e54440-c0bf-4d94-9540-7d9ea2882bc6)

Data governance settings:

![image](https://github.com/user-attachments/assets/7892e82b-155a-46c4-9ae1-4493a34a9f82)

Delivery channel settings:

![image](https://github.com/user-attachments/assets/22531760-3ddc-44fa-9f56-ef2239a679fa)

Once those settings are set all the other settings will be default so just confirm everything and finish it.

On the next page select "resources":

![image](https://github.com/user-attachments/assets/61f3d41b-b4cd-4052-8d9d-716e8003316d)

***
### Modifying a security group that AWS Config monitors

Now we want to go to VPC, select Security Groups, and select the group LabSG1:

![image](https://github.com/user-attachments/assets/68bd51f4-873b-45f2-b4f1-fbdcb045c312)

We want to edit LabSG1's inbound rules and add the 3 following rules:

![image](https://github.com/user-attachments/assets/38fef5a2-6bb4-4731-ae95-054a08301b97)

That is all for this step.

***
### Creating an AWS Config rule that calls a Lambda function

We now want to go back to config and select rules and add a rule:

![image](https://github.com/user-attachments/assets/6770ab76-7697-4d75-8a9a-89ee5489a408)

Select "Create custom Lambda rule"

Detail settings:

![image](https://github.com/user-attachments/assets/9f0d888d-e379-4ea1-94b2-dbfde1740710)

Evaluation mode settings:

![image](https://github.com/user-attachments/assets/412b18ab-baf2-41f2-817f-5b2188542193)

Parameter settings:

![image](https://github.com/user-attachments/assets/9da86bc1-a4da-44a5-aa4f-d6b932ed1122)

The final settings should look something like this:

![image](https://github.com/user-attachments/assets/192168cd-f5af-40d9-b54d-bc9c42dfc713)

If so- save.

Now select the link for "EC2SecurityGroup" and take a look over the information:

![image](https://github.com/user-attachments/assets/741a5b85-06aa-4e07-9e13-7ab5efe3f58a)

***
### Revisiting the security group configuration

Now we want to go back to VPC and we will be checking the security groups again.

LabSG1's inbound rules should now look like this:

![image](https://github.com/user-attachments/assets/2ad47e47-74cc-492d-b694-50f213111129)

***
Note from lab: Recall that you defined inbound rules for SMTPS and IMAPS, as well as HTTP and HTTPS, on this security group. However, the rules for SMTPS and IMAPS no longer exist. Also, recall that you set the IP version for all rules to only IPv4, but now the HTTP and HTTPS rules are defined for IPv4 and IPv6.

In summary, you modified the inbound rules in this security group to look like the ones in the following screenshot. However, they have been significantly modified to look like the previous screenshot.
***

Now we want to navigate to the Lambda console and under functions select awsconfig_lambda_security_group

Info about the code from the lab:

![image](https://github.com/user-attachments/assets/c97ff232-47bb-461d-9768-9d0cc35e781a)

***
### Using CloudWatch logs for verification

Now we want to navigate to CloudWatch and navigate to the Log groups tab and select awsconfig_lambda_security_group: 

![image](https://github.com/user-attachments/assets/8ac22bec-1b81-4e99-999e-0785b2909db1)

in the log streams section of the page select "search all" and on the next page filter for "revoke all":

![image](https://github.com/user-attachments/assets/427ba9a0-a1ec-42ee-8292-34efcd22d739)

That is the end of the lab.

***
### Deliverables:

![image](https://github.com/user-attachments/assets/78570ce7-02e9-459e-82e0-0ce998ec71f2)

![image](https://github.com/user-attachments/assets/cb5c1849-d1dc-4432-a85e-4967ebe46244)

