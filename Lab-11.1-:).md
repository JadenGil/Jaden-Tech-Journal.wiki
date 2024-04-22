## Metasploit Vulnerabilities

To get started it is important to find the open ports on 10.0.5.28. After that, you will see that the server uses an HTTP server and through this you will see phpmyadmin. From here I found the version number which is 4.8.1.

Once I got the version number I went to exploitdb and looked up the version number I found for phpmyadmin. doing this presented me with 2 different numbers, one of them is EDB-ID and the other is CVE. CVE is the important one here.

We will be using metasploit in order to compromise nancurinir. We will look inside the Metasploit modules for any phpmyadmin exploits.

This is the command I ran:

![image](https://github.com/JadenGil/Jaden-Tech-Journal/assets/90208715/4da455d5-5caf-42a7-b19f-a098893b0957)

It gets a bit tedious after this because you have to look through each in order to find "CVE" I was able to find it in `/usr/share/metasploit-framework/modules/exploits/multi/http.phpmyadmin_lfi_rce.rb`

![image](https://github.com/JadenGil/Jaden-Tech-Journal/assets/90208715/3ab4e307-703e-4d7d-a034-3dd57dafb450)

## Using Metasploit:

To get into the Metasploit console you'll want to use the command `msfconsole`

![image](https://github.com/JadenGil/Jaden-Tech-Journal/assets/90208715/e1e43f11-cb7f-4748-9371-baf9c9061971)

Once in the console we can do a lot of things but to start we want to tell metasploit what exploit we want to use and I did so by typing `use exploits/multi/http.phpmyadmin_lfi_rce`

Once you let it know what exploit you want to use you can do a number of things but you should always check your options to see whats available in that exploit. To do this just type "options" the command line

![image](https://github.com/JadenGil/Jaden-Tech-Journal/assets/90208715/b18f161f-898e-4104-873e-9d7a927fd6ae)

It's important to set the following settings when using this exploit or it wont work properly and after you set those settings you can run exploit:

![image](https://github.com/JadenGil/Jaden-Tech-Journal/assets/90208715/91e270f3-69d8-478a-8940-1339eb217e07)

Once you run exploit this is what you'll be presented with:

![image](https://github.com/JadenGil/Jaden-Tech-Journal/assets/90208715/2a510219-c07d-400e-9cdb-310cddb9b783)

To make sure that you're in the session run `session 1`

![image](https://github.com/JadenGil/Jaden-Tech-Journal/assets/90208715/d2bde5dc-4984-471c-86ed-d39ae9bf5d88)

It'll likely tell you that the session is already interactive but you should always do this just to make sure.

You can then run guid

![image](https://github.com/JadenGil/Jaden-Tech-Journal/assets/90208715/6e052ce1-44b6-4c5b-bc75-dc961115dc42)

Once you do that run `shell` and then `python3 -c 'import pty; pty.spawn("/bin/bash")'` You'll also want to **make sure** you `su gandalf` and long in so you can get the needed information

User-Flag:

![image](https://github.com/JadenGil/Jaden-Tech-Journal/assets/90208715/6a221013-822f-4804-8680-95f58dc4a7f8)

You need to `su root` to make more progress but just that command wont work because we don't know the root password but if we use the command `sudo su root` it'll bypass the need for the root password and it'll just accept gandalfs password

![image](https://github.com/JadenGil/Jaden-Tech-Journal/assets/90208715/1651b913-0142-44f0-9816-083895e3296f)

Root-Flag:

![image](https://github.com/JadenGil/Jaden-Tech-Journal/assets/90208715/255a2819-46e7-4440-903e-46f5c1d77627)

***
## Reflection:

Between the 2 methods we used metasploit is much easier to use as it has a more streamlined process the process of learning metasploit was also overall more enjoyable because I found it easier to wrap my head around