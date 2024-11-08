To start I logged into both the Kali and Windows machines.

Now in the Windows machine, I went to downloads opened the directory with minihttpd in it and moved the contents into the `tools` directory located in `C:`

![image](https://github.com/user-attachments/assets/e17a4040-1bdf-42c1-9f3a-9cc8a2da2600)

Then I Made the following changes to the .ini file:

![image](https://github.com/user-attachments/assets/41a46e1f-960b-4f70-abf7-24d920be6ed2)

Open admin CMD and cd into the minihttpd dir and in this dir run `install.bat` and you'll be given the following message:

![image](https://github.com/user-attachments/assets/da95aa4d-6623-4a57-b140-10cf402aae41)

Before changing into the Kali machine get the IP for the Windows box:

![image](https://github.com/user-attachments/assets/323766d0-cfb2-46c2-82e2-b462c82e160f)

We also need to add port 80 to the firewall on Windows:

![image](https://github.com/user-attachments/assets/8359c349-087d-44c4-a350-9f5d21db81e6)

Then navigate to that IP on Kali:

![image](https://github.com/user-attachments/assets/2f15931d-be36-451b-8a37-91a98cbef77e)

Then go to exploit-db and install the following exploit:

![image](https://github.com/user-attachments/assets/1f91fac3-a9d8-4081-89b9-cee37543d46e)

Open the downloaded file and delete the shell code! (Never run the exploit as stock you never know what could happen) Then comment out the payload and change the IP to the IP of the Windows box.

Note: Anything beyond the return and newline feed is the HTTP

Before creating a fuzzer it is important to understand the protocol and application

Now on the Kali box open burp suite go to `proxy` and turn intercepted "on" and then open browser and in the search bar navigate to the IP address of the Windows box.

![image](https://github.com/user-attachments/assets/5c2ca3aa-d8bd-40af-8335-70360755d85d)

After making edits to the exploit file go back to the Windows box, make a temp dir in the minihttpd dir, and stop and start HTTPD Service

![image](https://github.com/user-attachments/assets/3e7dc826-c791-4734-b70b-8b10ddba72e4)

Then run the exploit again and you'll have access to the Log

![image](https://github.com/user-attachments/assets/42d17730-e6f4-4ec5-be95-4c6f0af9549f)

Then on the desktop run the debugger as administrator (It is important that you run it as admin)

Now in the debugger do `file` > `attach` > select httpd service > `attach` and then you'll be presented with the following:

![image](https://github.com/user-attachments/assets/77a439d4-99f0-4c16-b36b-81619374f98f)

By hitting the "play" button on the top bar it'll run. Then go back to the Kali box and re-send the payload
