# Installing and configuring Sysmon:

Using this website: https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon I downloaded sysmon onto the Windows machine (wks1) extracted the file and moved the contents to the `Tools` directory,

Before installing I downloaded the sysmon config from this github: https://github.com/SwiftOnSecurity/sysmon-config and added `sysmonconfig-export.xml` into the `Tools` directory

Now with the files in the `Tools` directory open CMD as administrator, cd into `C:\Tools`, and enter the following command:

![image](https://github.com/user-attachments/assets/41d489eb-3f8a-4357-97ea-89978729efd1)

Now if you take a look in Windows Event Viewer you will see Sysmon is operational.

Deliverable 1:

![image](https://github.com/user-attachments/assets/427227dd-7df1-4d66-aed5-58138a1dfa1c)

***
# Lateral Movement:

To start off this section we have to make two files `users.txt` and `passwords.txt` where we are saving the usernames and passwords for the users on the domain.

![image](https://github.com/user-attachments/assets/ffce854e-61cd-4519-b624-1983772c6c7d)

Now we will want to install crowbar. Just typing in `crowbar` to the terminal will install it if not already installed:

![image](https://github.com/user-attachments/assets/f6acad7a-5045-4ac2-8c40-5df64cd860de)



