# Making it so 192.168.11.0 IP's Cannot Ping PC5:

Commands used:

```
R3# configure terminal
R3(config)# ip access-list standard STND-1
R3(config-std-nacl)# deny 192.168.11.0 0.0.0.255
R3(config-std-nacl)# permit any
R3(config)# interface Serial0/0/0
R3(config-if)# ip access-group STND-1 in
R3(config-if)# end
R3# write memory
```

PC3 Blocked Ping:

![image](https://github.com/user-attachments/assets/1ef380c3-7ed0-4fca-842d-569d406b6e10)

PC4 Blocked Ping:

![image](https://github.com/user-attachments/assets/3d01446e-2ea9-4f08-84fe-3446e86ed299)

***
# R2 ACL Setup:

Commands Used:

```
R2# configure terminal
R2(config)# ip access-list extended EXTEND-1
R2(config-ext-nacl)# deny ip 192.168.10.0 0.0.0.255 host 200.200.200.1
R2(config-ext-nacl)# permit ip any any
R2(config)# interface Serial0/0/0
R2(config-if)# ip access-group EXTEND-1 out
R2(config-if)# end
R2# write memory
```

This configuration will keep any traffic from the 192.168.10.0/24 network from reaching the 200.200.200.1 host while allowing all other outbound traffic on the Serial 0/0/0 interface of Router 2.

PC1 Failed Ping to 200.200.200.1 and Successful Ping to 192.168.30.10:

![image](https://github.com/user-attachments/assets/f5aa9460-076a-4ab6-b3e1-1dec7f967464)

***
# VTY Exercise:

Commands Used:

```
R1# configure terminal
R1(config)# ip access-list standard STND-2
R1(config-ext-nacl)# permit 10.2.2.0 0.0.0.3
R1(config-ext-nacl)# permit 192.168.30.0 0.0.0.255
R1(config-ext-nacl)# deny any
R1(config-std-nacl)# exit
R1(config)# line vty 0 4
R1(config-line)# access-class STND-2 in
R1(config-line)# end
R1# write memory
```
Failed Telnet from R2 after implementation:

![image](https://github.com/user-attachments/assets/da40e8a9-2aa1-40bb-9149-a9b67c1b47c7)

Successful Telnet from R3 after implementation:

![image](https://github.com/user-attachments/assets/5ca8ef1c-9b04-4851-bc5d-e6df5a74c125)

***
# Reflection:

Overall this lab wasn't too hard to grasp. It was mostly a lot of small troubleshooting issues due to me either misreading/misunderstanding the commands in the documentation I was referencing but it didn't take very long to get done and I don't have much to note other than that.