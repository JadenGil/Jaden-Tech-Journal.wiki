### Starting Off:

to start off the assignment it's important to find the IP address that Nancinir is running on. I did this by using the NSLOOKUP command as always. At its point it is easy to assume that the host website will fall under "shire.org" so I ran the command `nslookup nancinir.shire.org 10.0.5.22` to find that is running off of the IP address 10.0.5.28. It is important to use the DNS server 10.0.5.22 in this case as this is the DNS that most of the other servers have fallen under.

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

***


