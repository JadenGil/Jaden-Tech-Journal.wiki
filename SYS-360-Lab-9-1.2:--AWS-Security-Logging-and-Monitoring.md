### Creating a CloudTrail trail with CloudWatch Logs enabled

For this lab, we will want to access CloudTrail:

![image](https://github.com/user-attachments/assets/ed696556-e909-4523-9c10-c84dbeb9314c)

We want to select "Event History", change the Lookup attributes tab to "Event Source", search for `cloudformation.amazonaws.com`, and select the "Create Stack" action:

![image](https://github.com/user-attachments/assets/2a1ad0a7-6943-4dae-a436-efb6a9f0d382)

***
Note from lab: The event history exists by default in each Region. The history shows events from the last 90 days for the Region that you are viewing. This view is limited to management events with create, modify, and delete API calls and account activity. To maintain a record of account activity that extends past 90 days, including all management events with the option to include data events and read-only activity, you need to configure a CloudTrail trail. You will do this in the next step.
***

Now we want to go to "Trails" and select "Create Trails" 

![image](https://github.com/user-attachments/assets/4f42a43f-1502-415f-acd1-731e3448a7aa)

And we want the settings to be the following:

![image](https://github.com/user-attachments/assets/019798bd-2577-4148-8ac4-9d6e0a196e5e)

On the next page we can keep the default settings 

***
Note form lab: This is where you would complete the process to create the trail. However, the user that you are logged in as does not have the necessary permissions to create a CloudTrail with CloudWatch Logs enabled. This is because of the security restrictions placed on AWS accounts that are used for labs.
***

We can now cancel the process.

LabCloudTrail already exists however so we can take the time to analyze that.


***
### Creating an SNS topic and subscribing to it\

Navigate to SNS:

![image](https://github.com/user-attachments/assets/567dc819-0ce7-4329-92de-c49d41909d4a)

Then select "Topics" and "Create Topic"

![image](https://github.com/user-attachments/assets/2d1a5d7a-3e26-4a3f-94a5-903cf8106c3d)

Add the following settings and create:

![image](https://github.com/user-attachments/assets/647a2e9d-fd35-4a18-abbc-0ee59f05efeb)

Now within our new topic select "Create Subscription":

![image](https://github.com/user-attachments/assets/dc06d4ad-34ca-4e87-9fcc-dcbf9af85d28)

Use the following settings and create:

![image](https://github.com/user-attachments/assets/c70e367a-c191-4dd0-b4b5-e0d8bbdd5c28)

Email notification:

![image](https://github.com/user-attachments/assets/f5a578ba-b382-4834-a5f9-da997ca3b735)

Once you receive the email notification select confirm subscription in the email:

![image](https://github.com/user-attachments/assets/ec6e64a3-5832-4eff-9430-a3e2ff08febd)

***
### Creating an EventBridge rule to monitor security groups

Now we want to access the amazon EventBridge:

![image](https://github.com/user-attachments/assets/6d12e3ec-cdf0-4369-a972-e20c86848422)

We can then scroll down and select "Create Rule"

![image](https://github.com/user-attachments/assets/d9e0d0df-53b0-4ac3-80e9-10ef4b81ccce)

Leave the settings default on the first page after naming it. On the second page set the following settings:

![image](https://github.com/user-attachments/assets/ffaa8910-02dc-419f-8130-11d88fd1de7f)

On the third page use the following settings:

![image](https://github.com/user-attachments/assets/20c3558f-16ee-4eb2-8dd4-541f72591609)

When configuring input transformer enter `{"name":"$.detail.requestParameters.groupId","source":"$.detail.eventName","time":"$.time","value":"$.detail"}` into "Input Path"

Then enter `"The <source> API call was made against the <name> security group on <time> with the following details:"
" <value> "` In the "Template" field

Then select next, next, create rule.

We then want to go to EC2 and edit the instance "LabInstance" And then edit inbound rules on the SecGroup for LabInstance by adding an option for SSH. 

Then go back to cloudtrail event history and select the following:

![image](https://github.com/user-attachments/assets/f6762e79-4b1f-4b24-9599-13d51d850595)

We will also have gotten an email notification:

![image](https://github.com/user-attachments/assets/9a400fc3-2bb5-42d1-ba8a-17304efadeda)

***
### Creating a CloudWatch alarm based on a metrics filter

Navigate to CloudWatch and select Log groups then CloudTrailLogGroup and under actions Create metric filter:

![image](https://github.com/user-attachments/assets/dbe35715-fb98-4f6a-ba9f-b02471990837)

Copy this into filter pattern: `{ ($.eventName = ConsoleLogin) && ($.errorMessage = "Failed authentication") }`

Then on the next page enter the following settings:

![image](https://github.com/user-attachments/assets/9b4b230e-73c7-40e7-869c-1c197425b553)

Then hit next twice and create the filter.

Then in metric filtered check the box next to ConsoleLoginErrors and select Create Alarm:

![image](https://github.com/user-attachments/assets/ce8a70c8-b2bd-482a-87cf-d6baaa6a5fbf)

Then under conditions select the following settings:

![image](https://github.com/user-attachments/assets/ebbcb923-051f-4304-a64d-ce3e5d577439)

Use the following for configure actions:

![image](https://github.com/user-attachments/assets/9947cf7f-cef5-48c7-bff9-7802f3c5f372)

Name the alarm "FailedLogins" and create the alarm

Now navigate to IAM and select "Users" and then select "Test"

Then copy the login link and copy it into a new tab and fail the login at least 3 times before reestablishing the connection.

we will then receive another email:

![image](https://github.com/user-attachments/assets/cead1522-4eb2-4940-b0a4-891a11127ae3)

***
### Querying CloudTrail logs by using CloudWatch Logs Insights

Deliverable 1:

![image](https://github.com/user-attachments/assets/8d89eb41-428f-4047-bf15-b9bc182cb4e1)


Deliverable 2:

![image](https://github.com/user-attachments/assets/582671db-6312-4199-bac4-8be18e914311)
