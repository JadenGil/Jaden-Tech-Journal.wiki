### Starting Off:

to start off the assignment it's important to find the IP address that Nancinir is running on. I did this by using the NSLOOKUP command as always. At its point it is easy to assume that the host website will fall under "shire.org" so I r+an the command `nslookup nancinir.shire.org 10.0.5.22` to find that is running off of the IP address 10.0.5.28. It is important to use the DNS server 10.0.5.22 in this case as this is the DNS that most of the other servers have fallen under.

![image](https://github.com/JadenGil/Jaden-Tech-Journal/assets/90208715/35bb1fa1-626d-4a5f-bcee-f4e18692bfee)

This is the webpage:

![image](https://github.com/JadenGil/Jaden-Tech-Journal/assets/90208715/ad12fe9f-5aa3-490d-afd7-5365750e304f)


***
### Getting the Open Ports:

To do this it is done the same way as the other labs using NMAP. I used the command `nmap -A -sV 10.0.5.28` in this instance and found the only open port is 80:

![image](https://github.com/JadenGil/Jaden-Tech-Journal/assets/90208715/a2560abd-90b9-47fa-aa0d-c629226bfedb)


***
### Finding Nancinir Vulnerabilities:

Just like the other labs dirb is our best friend here and we can use the command `dirb HTTP://10.0.5.28/` by doing this you can see that there is phpmyadmin on the server and that that will most likely be our ticket to exploitation. After doing research on the exploit-db I was able to find a few Exploits on phpmyadmin ver. 4.8.1 here are the links to those exploits:

https://www.exploit-db.com/exploits/50457

https://www.exploit-db.com/exploits/44928

https://www.exploit-db.com/exploits/44924

Now that I know these exploits I can utilize the searchsploit command in kali:

![image](https://github.com/JadenGil/Jaden-Tech-Journal/assets/90208715/34338f24-f157-43fc-a4ef-53dd91d780a1)

Once I found this I went to this page and was presented with this:

![image](https://github.com/JadenGil/Jaden-Tech-Journal/assets/90208715/31172a70-9e07-4b66-bd80-adbb484ae273)

Because of the other page I was able to find that the username is obviously gandalf but the password is a bit tricky to find if you don't know where to look but it is also hidden just below the surface on the main page. Just inspect the page and there should be a keyword that pops out

![image](https://github.com/JadenGil/Jaden-Tech-Journal/assets/90208715/4a8a4a51-2ecb-404d-9a99-e7b882de2411)

Use those as the username and password and you're in. Super easy!

![image](https://github.com/JadenGil/Jaden-Tech-Journal/assets/90208715/569fe307-6794-415f-ab1b-1b195931896f)

***
### Gaining a Foothold

Once you're logged in it's fairly easy to gain a foothold 

You'll first want to enter MySQL:

![image](https://github.com/JadenGil/Jaden-Tech-Journal/assets/90208715/eebd35e8-1199-4724-a752-8fbb99189abc)

Scroll down to "user"

![image](https://github.com/JadenGil/Jaden-Tech-Journal/assets/90208715/3e2d2dcb-531f-4fd4-8c84-058ce48e3a03)

and edit "root"

![image](https://github.com/JadenGil/Jaden-Tech-Journal/assets/90208715/c5ef89b3-78cb-4bba-bfcc-cfeb2ddd3917)

When in editing mode you just need to scroll a bit and you'll find a hashed password in a section called "authentication_string"

![image](https://github.com/JadenGil/Jaden-Tech-Journal/assets/90208715/624c66fd-6c8e-44a2-a03f-cfc7f39c191e)

To unhash this I used the command `john --wordlist=/usr/share/wordlist/rockyou.txt gandalfhash.txt` and got this output:

![image](https://github.com/JadenGil/Jaden-Tech-Journal/assets/90208715/d48c0889-b1f6-4210-b967-78d781324ef2)

after doing this you'll want to make a backdoor on the network. I achieved this by using weevely

![image](https://github.com/JadenGil/Jaden-Tech-Journal/assets/90208715/381b153d-bfcc-483e-9528-8aa25dcaa116)

Started a server using python:
