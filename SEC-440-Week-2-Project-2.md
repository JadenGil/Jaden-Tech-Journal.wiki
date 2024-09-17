# Project Plan:

1. Beginning

1.1. Verify Network Configuration

Ensure that the OPT network and LAN are properly configured and can communicate with each other. Confirm that the WAN network is set up and can reach the OPT network.

1.2. Prepare Virtual Machines

Confirm that web01 and web02 are operational and accessible. Install and configure the operating system on the HAProxy servers.

2. Configure Load Balancers

2.1. Install HAProxy or Alternative

Install HAProxy on both load balancer servers. 

2.2. Configure HAProxy

Set up HAProxy configuration to balance traffic between web01 and web02. Ensure that HAProxy configuration handles failover if one of the web servers is down.

3. Set Up High Availability for Load Balancers


3.1. Install and Configure keepalive

Install the keepalived service on both load balancer servers.

Configure keepalived for VRRP to create a VIP that will float between the two load balancers.

Ensure keepalived is configured to monitor HAProxy and handle failover between load balancers.

4. Network Configuration

4.1. Configure VRRP

Set up VRRP on both load balancer servers using keepalive.

Assign a virtual IP address for the load balancers.

4.2. Configure Port Forwarding Rules

Set up port forwarding rules on the WAN firewall/router to route traffic to the VIP of the load balancers.

5. Web Server Configuration

5.1. Configure Web Servers

Ensure web01 and web02 have index pages that display their respective hostnames

Test the index pages by accessing them directly.

6. Testing and Validation

6.1. Test Web Traffic from WAN

Use curl from xubuntu-wan to the VIP of the load balancers to verify that traffic is properly routed to either web01 or web02.

6.2. Test Failover Scenarios

6.2.1. Bring down the active load balancer and verify that traffic is routed to the standby load balancer.

6.2.2. Bring down the active web server and ensure traffic is redirected to the operational web server.

6.2.3. Bring down the active load balancer and verify that traffic is still routed correctly through the standby load balancer.

***

WAN pinging OPT Test before fully getting started:

![image](https://github.com/user-attachments/assets/1e1f2ed2-9fa3-4b45-8d17-a296cb003f7c)

On Web02 I logged in and set the proper IP address using `NMTUI`

![image](https://github.com/user-attachments/assets/7f0ffb3b-4e74-4cd0-9255-628458168a72)

Both Web machines should be using "LAN" primarily.

To make sure that Web2 had its website up and running I installed httpd with `yum install httpd` and made sure to add it to the firewall with `sudo firewall-cmd --add-service=http --permanent` and `sudo firewall-cmd --reload` and once HTTP was installed I edited the index.html file and made the homepage for the website

index.html file on web2:

![image](https://github.com/user-attachments/assets/1f79eb0b-a279-4f0b-baa6-47095464a663)


Homepage on Google via Xubuntu:

![image](https://github.com/user-attachments/assets/e5186f2f-929b-4551-a25c-9a412cdf8647)

***
# Installing Haproxy:

Sources: https://www.liquidweb.com/blog/how-to-install-and-configure-haproxy-on-centos-7/

Installation of haproxy is more of the same when it comes to installation but there are a few important things to note.

Under no circumstances should HTTP be running at the same time as haproxy or it would be able to bind port 80

Syntax is incredibly important when making the .cfg file it is important to check all of the syntax before everything else

If needed it might be a good idea to restart the machine but when it boots back up make sure to `systemctl stop httpd` again and it should work!

This is my .cfg file for both Web01 and Web02:

![image](https://github.com/user-attachments/assets/c457d273-42d7-40d7-b041-6a689df74375)

Once this is all set up ***TAKE A SNAPSHOT OF THE VM***

***
# Keepalived:

The link above walks through the process of installation and setup so I'll share the screen caps of my conf files and show that each machine is properly running on a VIP.

Web01 conf file:

![image](https://github.com/user-attachments/assets/1d04e081-e00e-4965-926e-a69845f69115)


Web02 conf file:

![image](https://github.com/user-attachments/assets/1be2504c-d3f9-41fa-bce3-c4888b366b60)

VIP on Web02:

![image](https://github.com/user-attachments/assets/a2ed8a0a-3bf4-4367-b01e-54b7d7796c76)


VIP on Web01:

![image](https://github.com/user-attachments/assets/4fb221da-cf44-4fd3-8046-8ff1c9865ff3)

***





