DHCP Lab

To set up DHCP I did the following:

On MGMT01 I opened server manager and went to "add roles and features" selected AD01 and selected "DHCP" and installed it to the system

After DHCP had finished downloading I went into the DHCP settings for AD01 and created a new scope with using  10.0.5.150 - 10.0.5.175 as the IPs and 255.255.255.0 as the subnet. after the scope was set I moved over to WKS01 and changed it so the IP settings and DNS settings would automatically be set and I ensured that DHCP was enabled on the system. It took a bit but WKS01 eventually connected to the server and gained the IP of 10.0.5.150  