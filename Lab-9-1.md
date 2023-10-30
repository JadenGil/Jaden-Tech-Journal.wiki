MTL-Laptop IP and Netmask

![image](https://github.com/JadenGil/Jaden-Tech-Journal/assets/90208715/40a1b202-a0c6-4b24-9c70-db42daa2f360)


MTL-Router IP and Netmask (fa0/1)

![image](https://github.com/JadenGil/Jaden-Tech-Journal/assets/90208715/e6b7b0d7-61e0-4061-a640-a8b1d8d83909)

IP Route on MTL-Router

![image](https://github.com/JadenGil/Jaden-Tech-Journal/assets/90208715/b6221105-d610-4926-a1f3-241094ee39eb)

***
`show run info`

Current configuration : 758 bytes

!

version 12.4

no service timestamps log datetime msec

no service timestamps debug datetime msec

no service password-encryption

!

hostname Router

!

!

!

!

!

!

!

!

no ip cef

no ipv6 cef

!

!

!

!

!

!

!

!

!

!

!

!

spanning-tree mode pvst

!

!

!

!

!

!

interface FastEthernet0/0

 ip address 172.16.20.1 255.255.255.0

 duplex auto

 speed auto

!

interface FastEthernet0/1

 no ip address

 duplex auto

 speed auto

!

interface Serial0/1/0

 ip address 172.16.0.2 255.255.255.252

 clock rate 2000000

!

interface Vlan1

 no ip address

 shutdown

!

router ospf 1

 log-adjacency-changes

 network 172.16.0.0 0.0.0.3 area 202

 network 172.16.20.0 0.0.0.255 area 202

!

ip classless

!

ip flow-export version 9

!

!

!

!

!

!

!

!

line con 0

!

line aux 0

!

line vty 0 4

 login

!

!

!

end


***

BTV-Router IP and Netmask (fa0/0)

![image](https://github.com/JadenGil/Jaden-Tech-Journal/assets/90208715/7e8a9b8a-9c36-4799-8266-52789103de31)

BTV-Router IP and Netmask (fa0/1)

![image](https://github.com/JadenGil/Jaden-Tech-Journal/assets/90208715/f3b12d6f-ee7b-4743-bc09-e45a9223ac78)

BTV-Router IP and Netmask (Serial0/1/0)

![image](https://github.com/JadenGil/Jaden-Tech-Journal/assets/90208715/7095e638-bbd3-49c4-9f8c-b7dac79f9bd3)

BTV-Router Show ip route

![image](https://github.com/JadenGil/Jaden-Tech-Journal/assets/90208715/42980fb3-c65e-45fc-b4b2-e4d238f9bbc2)


***

Current configuration : 917 bytes

!

version 12.4

no service timestamps log datetime msec

no service timestamps debug datetime msec

no service password-encryption

!

hostname Router

!

!

!

!

!

!

!

!

no ip cef

no ipv6 cef

!

!

!

!

!

!

!

!

!

!

!

!

spanning-tree mode pvst

!

!

!

!

!

!

interface FastEthernet0/0

 ip address 172.16.10.1 255.255.255.0

 duplex auto

 speed auto

!

interface FastEthernet0/1

 ip address 192.168.2.2 255.255.255.252

 duplex auto

 speed auto

!

interface Serial0/1/0

 ip address 172.16.0.1 255.255.255.252

!

interface Vlan1

 no ip address

 shutdown

!

router ospf 1

 log-adjacency-changes

 network 172.16.10.0 0.0.0.255 area 202

 network 172.16.0.0 0.0.0.3 area 202

 default-information originate

!

router bgp 3033

 bgp log-neighbor-changes

 no synchronization

 neighbor 192.168.2.1 remote-as 1010

 redistribute ospf 1 

!

ip classless

!

ip flow-export version 9

!

!

!

!

!

!

!

!

line con 0

!

line aux 0

!

line vty 0 4

 login

!

!

!

end

***
Multilayer switch show ip route

![image](https://github.com/JadenGil/Jaden-Tech-Journal/assets/90208715/e0deeed7-0fb7-4d02-911e-5d2c7a7eab63)



