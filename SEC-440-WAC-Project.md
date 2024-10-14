# Pre-Reqs:

AD01 Must be connected to LAN

AD01 has been changed to have Update settings to "Manual":

![image](https://github.com/user-attachments/assets/27434e93-ea16-451e-a9c8-b345714ebbbc)

AD01 is set to EST:

![image](https://github.com/user-attachments/assets/28f85261-6cd1-48e7-8c3b-6fe3cb5d93c2)

Changed the Hostname to AD01

AD01 Connected to Ethernet with 10.0.5.5/24

![image](https://github.com/user-attachments/assets/c91c966b-b71c-46a0-929b-9f09886f5777)

Installed ADDS on AD01 on powershell using the command `Install-WindowsFeature -name AD-Domain-Services -IncludeManagementTools` It takes a bit to install:

![image](https://github.com/user-attachments/assets/2edfffe3-6f35-4c42-88c0-d9ec80c1e79d)


FS01:

Set to updates to manual

Set hostname to FS01:

![image](https://github.com/user-attachments/assets/d77cecfa-22b3-422e-a8ff-d0cd0d3a65af)

Connected FS01 to the internet:

![image](https://github.com/user-attachments/assets/198adfc5-37ae-4117-8db7-42604c59dfa6)

AD01 Connected to the internet:

