# Installing Zeek:

To install Zeek I copied the following into the terminal on my Ubuntu machine:

```
echo 'deb http://download.opensuse.org/repositories/security:/zeek/xUbuntu_22.04/ /' | sudo tee /etc/apt/sources.list.d/security:zeek.list
curl -fsSL https://download.opensuse.org/repositories/security:zeek/xUbuntu_22.04/Release.key | gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/security_zeek.gpg > /dev/null
sudo apt update
sudo apt install zeek-6.0
```

I then made a directory called "traffic"

![image](https://github.com/user-attachments/assets/aff3bf55-8e58-4db7-a6e0-9fac51ae29da)

And copied the zeek files to the ubuntu machine by using SCP from Kali to the Ubuntu machine:

![image](https://github.com/user-attachments/assets/5b82f648-ff78-4c72-b00b-4ba2cc83ee95)

I then edited my .bashrc file and added the following to the bottom of the file:

![image](https://github.com/user-attachments/assets/06be01c6-cf6c-487f-a725-55d3d86af67d)


Deliverable 1:

![image](https://github.com/user-attachments/assets/ab136859-7453-41f4-b47f-23f412ded725)

***
# Capturing and analyzing:

To start I tested zeek with a simple command. I used the command `sudo /opt/zeek/bin/zeek -i ens160 –C -w traffic.pcap` and saved the traffic.pcap file in the "traffic" folder

I then checked the pcap file

Deliverable 2.1:

![image](https://github.com/user-attachments/assets/697b049e-dd5e-4ae0-9d1d-79381955eaf4)

***

Deliverable 2.2:

![image](https://github.com/user-attachments/assets/231543f0-68ed-4106-af78-7c7b3628c101)

There were 8 files created.

What do the files represent?

Conn.log - Network Connections

dns.log - DNS requests and responses

files.log - file transfers over the network

ocsp.log - Info about OCSP requests

packet_filter.log - active capture filters

reporter.log - Internal notifications and errors

ssl.log - SSL/TLS Connectioins

x509.log - X.509 Certificates

***

Deliverable 2.3  – Check the contents of the “conn.log” file. What do the headers in the file mean, and what do values such as (ts, uid, id.orig_h, id.orig_p, etc) represent?:

ts -The timestamp of when the connection was first made

uid - The Unique identifier for the connections

id.orig_h - The source IP address

id.orig_p - The source port

id.resp_p - The responding/destination port

proto - The protocol used in the connection

service - The detected application protocol

duration - The amount of time the connection lasted (in seconds)

orig_bytes - The # of bytes sent by the originator 

resp_bytes - The # of bytes sent by the responder

conn_state - The state of the connection and it's outcome

local_orig - Indicates if the original sender is a local host or not

local_resp - Indicates if the responder is a local host

missed_bytes - The # of bytes missed in the connection

history - Shows a string describing the packet-level history of the connection

orig_pkts - The # of packets sent by the originator

resp_pkts - The # of packets sent by the responder

resp_ip_bytes - The total size of IP packets sent by the responder

tunnel_parents - Says if the connection was encapsulated in a tunnel

![image](https://github.com/user-attachments/assets/32b2f3de-fe95-4f96-92bb-a6330c00b610)

***

Using zeek-cut:

![image](https://github.com/user-attachments/assets/63ad3346-104e-4aff-8642-357df10eb000)

when using `cat conn.log | zeek-cut id.orig_h id.orig_p id.resp_h id.resp_p proto` What are the results displayed, and how could we add to those results the duration and a unique identifier for each entry?

Deliverable #2.4:

The results displayed are the id.orig_h, id.orig_p, id.resp_h, id.resp_p, and proto (which I described the purpose of in the deliverable above) and it show's these results in a more manageable and readable fassion.

To add the duration and a unique identifier for each entry all we need to do is edit the command like this:

`cat conn.log | zeek-cut id.orig_h id.orig_p id.resp_h id.resp_p proto duration uid`

Output:

![image](https://github.com/user-attachments/assets/4ce3ce9c-b0eb-424e-a47e-73581d7e103d)

***

Deliverable #2.5 – Where did you find the details for the domains you accessed in your testing? Provide answers for each of the three tests you made at the beginning of this part of the lab.

The details for the accessed domains are located in dns.log and we can find more specific information using zeek-cut

![image](https://github.com/user-attachments/assets/758eec3b-ff7a-44ac-99f5-e070844cad5f)

***
# Configuring Zeek using ZeekControl

To access Zeek control we can use the command `sudo /opt/zeek/bin/zeekctl` and we will be given the zeekcontrol terminal:

![image](https://github.com/user-attachments/assets/469f7e7e-f642-4ebc-8d7f-7071cdc55a00)

