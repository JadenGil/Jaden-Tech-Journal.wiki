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