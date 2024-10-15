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

![image](https://github.com/user-attachments/assets/94352139-30cb-4340-b6ee-b07801537f60)

***
# Creating an admin account and domain on AD01:

Guide Used:

https://www.whitewinterwolf.com/posts/2017/09/26/how-to-create-an-active-directory-domain/

In Server manager click on the flag icon (there should be a yellow alert on it if not just wait for things to load) and you should get the option to Promote the server to a domain controller:

![image](https://github.com/user-attachments/assets/80d653f5-d744-4d8d-a7a4-2355eebc304a)

After that you'll want to make a new forest and give it a name. Mine is jaden.local

![image](https://github.com/user-attachments/assets/cba11a83-4e4b-427e-8958-c6b37b209145)

There will be some other steps but the wizard will walk you through them when you install everything the computer will reset.

With jaden.local made I did a test ping on AD01 to make sure it was live:

![image](https://github.com/user-attachments/assets/d7d12291-0e0b-4385-8eea-59c5a938f547)

Created an administrative user:

![image](https://github.com/user-attachments/assets/c18d7342-e332-4222-a825-ad8d24dd9ec6)

Created a domain user:

![image](https://github.com/user-attachments/assets/21fb16f1-a307-44a1-a0fb-7c62c53f0af5)

***
# Adding FS01 to the domain:

In order to add FS01 to the domain it is important to change the systems DNS to the IP address of AD01 which is 10.0.5.5:

![image](https://github.com/user-attachments/assets/30a629e8-4b51-4785-a0d0-e8bc1afee5cd)

Once this is done you can enter PowerShell and go into sconfig and select `1` to add FS01 to jaden.local after following the steps the computer will reset and you'll be in jaden.local:

![image](https://github.com/user-attachments/assets/584fc7df-d93f-4191-bc1b-29f84954918a)


Test ping to show connectivity:

![image](https://github.com/user-attachments/assets/ea063ac8-d65c-4f16-bcbb-76545181aace)

***
# Adding wks1 to the domain:

Guide used:

https://www.itechguides.com/join-windows-10-to-domain/

This is a little more complicated than FS01 since wks1 doesn't allow you to enter sconfig but to start off it is important to make the DNS on wks1 the IP address of ad01

From the desktop enter control pannel > Select "System and Security" > Select "System" > Select "Change Settings" >  Select "Change"

Enter the following:

![image](https://github.com/user-attachments/assets/33a6f987-5679-4078-9232-1e7f68c6d2c6)

The computer will reset and you'll be part of the domain!

Ping to ensure connectivity:

![image](https://github.com/user-attachments/assets/e9d37f70-8a39-4608-a58b-84736476d873)

***
# Deliverable 1 Installing Windows Admin Center on FS01:

Guide Used:

https://petri.com/how-to-install-and-use-windows-admin-center/

The first thing that FS01 will need is a browser to access Windows Admin Center. To Intall that I went into powershell and entered the following command:

`$LocalTempDir = $env:TEMP; $ChromeInstaller = "ChromeInstaller.exe"; (new-object System.Net.WebClient).DownloadFile('http://dl.google.com/chrome/install/375.126/chrome_installer.exe', "$LocalTempDir\$ChromeInstaller"); & "$LocalTempDir\$ChromeInstaller" /silent /install; $Process2Monitor = "ChromeInstaller"; Do { $ProcessesFound = Get-Process | ?{$Process2Monitor -contains $_.Name} | Select-Object -ExpandProperty Name; If ($ProcessesFound) { "Still running: $($ProcessesFound -join ', ')" | Write-Host; Start-Sleep -Seconds 2 } else { rm "$LocalTempDir\$ChromeInstaller" -ErrorAction SilentlyContinue -Verbose } } Until (!$ProcessesFound)`

Then go to microsoft.com/en-us/evalcenter/download-windows-admin-center

And download Windows Admin Center and run the msi file.

When in the setup wizard it's okay to select the default options unless this is being used for something more specific but for the sake of simplicity I'll just be using the defaults. Once the wizard finishes install you should see this:

![image](https://github.com/user-attachments/assets/91f9d4f0-6bee-4681-9337-6ed2f7d24d93)

Opening that webpage will bring you to this page:

![image](https://github.com/user-attachments/assets/c4979240-8813-4acc-ac60-c9758bf19b5c)

(NOTE: You will be prompted to log in for this just use the username and password for the admin account)

Deliverable:

![image](https://github.com/user-attachments/assets/2abc208c-5737-4ab6-95db-ea65ddb3e790)

***
# Deliverable 2 Adding WAC Extensions:

Adding the extensions was simple after I added my Admin user to the `Domain Admins` group in AD;UC

Just select Settings > Extensions > Select desired extension > Install > Wait for them to install and refresh

Deliverable 2:

![image](https://github.com/user-attachments/assets/72da3f72-b783-4635-a85f-ed6346030acf)

![image](https://github.com/user-attachments/assets/719fd9a5-da9f-4646-a843-316b5c38dd7f)

***
# Deliverable 3 Remote Powershell access:

This part was really simple. Log into AD01 on WAC and Powershell is an option on the tool bar. log in and you're good:

![image](https://github.com/user-attachments/assets/24c1da4b-79c8-485a-84a1-2bd77923de18)

***
# Deliverable 4 WAC remote connection to WKS1:

