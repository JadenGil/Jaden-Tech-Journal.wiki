# Pre-Lab

Before starting this lab I opened the Options menu, went to misc, set the Auto File Backup Interval to 1 minute, and saved my file as NET-330-Lab-4-1-Jaden

***

Subnet table:

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-98f529e2-7fff-e75d-beaa-075bb4bfe00c"><div dir="ltr" style="margin-left:0pt;" align="left">

VLAN | VLAN_NAME | Hosts Needed | Network | Netmask | Host range
-- | -- | -- | -- | -- | --
100 | Clinic | 300 | 10.4.0.0 | /23 | 10.4.0.1 - 10.4.1.254
110 | Visitor | 300 | 10.4.2.0 | /23 | 10.4.2.1 - 10.4.3.254
200 | Office | 300 | 10.4.4.0 | /23 | 10.4.4.1 - 10.4.5.254
210 | Counseling | 150 | 10.4.6.0 | /24 | 10.4.6.1 - 10.4.6.254
1 | Default | 150 | 10.4.7.0 | /24 | 10.4.7.1 - 10.4.7.254

</div></b><!--EndFragment-->
</body>
</html>
***

This is the design of my workspace before connecting anything or assigning IPs

![image](https://github.com/JadenGil/Jaden-Tech-Journal/assets/90208715/e898ce20-fb61-4fde-9f2b-416f81282e3e)

***

To start the connection process I added all of the VLANs listed on the table above to all of the routers.

After that I added trunk ports to Noth, South, and Data Center Cores

fa0-6 are assigned to Clinic on each wing
fa7-10 are assigned to Visitor on each wing
fa11-17 are assigned to Office on each wing

***

DHCP Server setup:

![image](https://github.com/JadenGil/Jaden-Tech-Journal/assets/90208715/3ea3a879-a330-4f8c-bcbb-617ca347d57d)

PC properly getting IP address via DHCP

![image](https://github.com/JadenGil/Jaden-Tech-Journal/assets/90208715/a213ac5a-5fbe-4d3a-9cdd-54ccc7474ba0)


I then added another PC to the south router and made sure that it too was able to connect through DHCP

![image](https://github.com/JadenGil/Jaden-Tech-Journal/assets/90208715/c6958f2f-0f2e-4ff9-91cf-4eefd89cdeff)

And then I ran a ping between the north and south PCs

![image](https://github.com/JadenGil/Jaden-Tech-Journal/assets/90208715/49e5fa68-d310-4557-8762-465916ba36ba)

I then set up my DNS server with the IP address of  10.4.6.3 and made sure It worked on both PCs:

![image](https://github.com/JadenGil/Jaden-Tech-Journal/assets/90208715/f7eda943-0c21-4b51-91dc-f525a11df0ea)
![image](https://github.com/JadenGil/Jaden-Tech-Journal/assets/90208715/181b4667-a1f2-4d3f-91ad-f58754f27f43)
![image](https://github.com/JadenGil/Jaden-Tech-Journal/assets/90208715/5f589270-f8b7-4420-9858-19ddcc1527ea)

***

These are the updated DHCP settings the DNS IP should be the same between every single server

![image](https://github.com/JadenGil/Jaden-Tech-Journal/assets/90208715/8cfd2719-5dac-41bb-aaa3-6ff7cc005b09)

These are the DNS settings:

![image](https://github.com/JadenGil/Jaden-Tech-Journal/assets/90208715/ae9b2ff9-6ef1-4a4f-92a4-88eb78edd0ef)

Resolving ping by name:

PC0:

![image](https://github.com/user-attachments/assets/91dfd4eb-1a43-44f4-85df-19336d18689d)

![image](https://github.com/user-attachments/assets/4f99e812-826a-4b13-a732-24cee2d3bef1)


PC1:

![image](https://github.com/user-attachments/assets/ac360dc5-3d1d-4021-a13b-71426cb0a2ad)


