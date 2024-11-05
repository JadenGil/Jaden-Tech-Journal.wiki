# Setting up the Kali Box

To start things off I made sure that the Kali box was connected to my LAN cable and I added the following for network settings:

Setting VyOS rules:

```
set interfaces ethernet eth0 address 192.168.1.3/24
set interfaces ethernet eth0 description 'LAN'

set protocols rip interface eth0
set protocols rip network 192.168.1.1/24
set protocols static route 0.0.0.0/0 next-hop 192.168.1.3
set service dns forwarding allow-from 192.168.1.1/24
set service dns forwarding listen-address 192.168.1.1
set service dns forwarding system
set service ssh listen-address 0.0.0.0
set system name-server 192.168.1.1
delete protocols static route 0.0.0.0/0 next-hop 192.168.1.1
set nat source rule 10 source address 192.168.1.0/24
```

note: if there is an `ign` next to a file being downloaded on the terminal that means that file is being ignored

![image](https://github.com/user-attachments/assets/edf788ea-6ca4-4e8a-b2b5-4c57d3b50101)

Restart the network and the box will now be connected to the internet and we can move forward.

***
# Installing Sliver C2:

Installed Sliver using `sudo apt install sliver --fix-missing`

