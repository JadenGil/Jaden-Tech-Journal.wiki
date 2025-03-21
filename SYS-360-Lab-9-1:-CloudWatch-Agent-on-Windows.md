This lab was done by Jaden Gilmond and Sam Vaudo on TeamFore

### Creating an IAM Role:

Navigate to IAM and then select Roles and Create Role:

![image](https://github.com/user-attachments/assets/01efe495-1b51-4e33-812c-a531b3dd8775)

We want to use AWS service for the Trusted entity type and EC2 as the Use Case:

![image](https://github.com/user-attachments/assets/528fea6d-b07c-4ae9-90db-eec6a9b97185)

Then on the next page we want to set the following permissions:

![image](https://github.com/user-attachments/assets/4a5313d3-49fa-41e8-b170-1d6ede0c7435)

Then we want to set the name and description to the following:

![image](https://github.com/user-attachments/assets/6aa8fbaa-6c64-4685-a871-e519cc1d6b0f)

***
### Launch a Windows 2k22 Server-Base Instance

Then we want to launch a free tier instance with default settings:

![image](https://github.com/user-attachments/assets/eaa8b582-7fc2-43bb-a746-151aa46d3b32)

***
Note from lab: Make sure you have access to your AWS Key as you will need it to decrypt the Administrator password for RDP. In other words, create a new key and keep it!.
***
### Attach the IAM Role your created to Instance:

With our instance made we want to select our instance and select Actions --> Security --> Modify IAM Role

![image](https://github.com/user-attachments/assets/03199241-3d11-4994-8df5-71ef6f24ae6c)

And on the IAM role page select the following:

![image](https://github.com/user-attachments/assets/7cd818d5-355e-4811-8d79-4c3a5c3d76bd)

You should then see the following when the role is attached:

![image](https://github.com/user-attachments/assets/56799cd8-dbc2-4d37-9e7b-ad3e9e033f37)

***
### Download the CloudWatch Agent:

We will want to Connect to the EC2 Instance using Remote Desktop or Session Manager and once we're in the Windows desktop, open Windows PowerShell. and in PowerShell we want to get the CloudWatch Agent installation package invoking PowerShell’s Invoke-WebRequest cmdlet.

cmdlet:

`Invoke-WebRequest -Uri https://s3.amazonaws.com/amazoncloudwatch-agent/windows/amd64/latest/amazon-cloudwatch-agent.msi -OutFile $env:USERPROFILE\Desktop\amazon-cloudwatch-agent.msi`

![image](https://github.com/user-attachments/assets/cb3c04b6-9c39-4750-9ddc-45f75ad6a4d1)

We then want to run ` msiexec /i $env:USERPROFILE\Desktop\amazon-cloudwatch-agent.msi` in order to run the CloudWatch Agent MSI installer.

Running that command will open a window with a progress bar showing that everything is installing:

![image](https://github.com/user-attachments/assets/1c7764ed-b40b-4e47-bd1b-2fbafba9488b)

***
### Configuring and Activating the CloudWatch Agent:

We then want to run this code snippet ` & $env:ProgramFiles\Amazon\AmazonCloudWatchAgent\amazon-cloudwatch-agent-config-wizard.exe` this launches amazon-cloudwatch-agent-config-wizard.exe

This will then ask a lot of questions about what options will be enabled. We want to do the following:

![image](https://github.com/user-attachments/assets/168aac33-cba2-47a8-af1b-811d34c13c42)

Once all of that is done we want to run this code snippet `& $env:ProgramFiles\Amazon\AmazonCloudWatchAgent\amazon-cloudwatch-agent-ctl.ps1 -a fetch-config -m ec2 -c file:C:\\config.json -s` which applies the agent configuration by telling the CloudWatch Agent to fetch the config from the directory we ran the agent wizard in.

![image](https://github.com/user-attachments/assets/5373361a-3a6c-4488-ae7b-96dbe730746d)

***
### Viewing Windows Logs and Metrics in Cloudwatch:

We want to lock the screen and enter some bad passwords on the login screen

We then want to select our instance in Cloudwatch:

![image](https://github.com/user-attachments/assets/e9856c16-a8da-4f93-b14a-0a9cb9fc497b)

Entering failed in the searchbar will show the failed password attempts:

Deliverable 1:

![image](https://github.com/user-attachments/assets/db975514-e12f-429b-a602-6c6bbe26ed23)

Then under Metrics --> all metrics

Deliverable 2:

![image](https://github.com/user-attachments/assets/e951150b-85b5-49a9-b600-358623f1f335)