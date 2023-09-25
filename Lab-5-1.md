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


