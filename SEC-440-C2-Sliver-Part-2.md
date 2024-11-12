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

On the Windows machine, remote desktop must be enabled. This is simple to do just type "Remote desktop settings" into the search bar and you'll see a button to enable it.

Now on the Kali machine run the following command with the files that were made before

Deliverable 2:

![image](https://github.com/user-attachments/assets/193cdbe1-46c1-4905-9958-dabdc5a79a1c)


Using hydra you can achieve a similar result.

Deliverable 3:

![image](https://github.com/user-attachments/assets/125b7cfa-1bbe-464f-8420-c77af95fd4f3)

Using "xfreerdp" we can rdp into the Windows machine with the information (admin or not) 

Deliverable 4:

![image](https://github.com/user-attachments/assets/c9175581-fcfc-4ad5-865f-87bdafa278fa)

On the Kali machine start Sliver-server and Sliver-client and on the server start MTLS then back on the Windows machine run the implant from last time as administrator

![image](https://github.com/user-attachments/assets/5f24043f-2292-40fc-bfd7-b3b0c0ba742a)

Now that we're connected to the kali machine go back into sliver and run the commands `execute -o hostname` and `execute -o Net localgroup administrators`

![image](https://github.com/user-attachments/assets/c576e448-058c-4f2a-b4d7-08929e6b22bd)

Then we can run the command `execute -o powershell Get-MpComputerStatus`

Deliverable 5:

![image](https://github.com/user-attachments/assets/72c5de7c-43b2-48be-9470-1d719bdb3055)

Now we need to download the Sysinternals to the Kali box which we can download here: https://learn.microsoft.com/en-us/sysinternals/downloads/sysinternals-suite 

Once they're downloaded we need to make sure they're copied into “/var/www/html/files/” Once they are we can upload this to the Windows machine with Sliver:

![image](https://github.com/user-attachments/assets/e86b1416-3d46-442c-ab8a-dad53be22122)

Deliverable 6:

![image](https://github.com/user-attachments/assets/69c7beec-ab96-471e-bca6-207468437c4d)

Now we will be simulating mimikatz.

We start this in the Kali box using the command `git clone https://github.com/g4uss47/Invoke-Mimikatz`

The output should look like this:

![image](https://github.com/user-attachments/assets/a25891aa-6fcb-4d2f-9f56-089c46881a31)

Back in the terminal running sliver-client use the `shell` command. The output should look like this:

![image](https://github.com/user-attachments/assets/cba4a20d-2eeb-4776-b1e5-f55c8fb103f5)

***
# Method 2:

If you don’t want Mimikatz to touch the disk of your target, you can use these commands:

```
Import-Module .\Invoke-Mimikatz.ps1
Invoke-Mimikatz -Command "sekurlsa::logonpasswords"
```
Note: In order to get this to work I first had to run ` Set-ExecutionPolicy -ExecutionPolicy Bypass -Scope Process` It wouldn't work until I did this.

The output should look like this (Deliverable 7):

![image](https://github.com/user-attachments/assets/4203eb72-aa7d-428d-aee2-01ce898a8d72)

***
# Execution, Exfiltration, and Impact

