Once I started the lab I opened R1 and entered the following commands

`Router>enable`

`Router#configure terminal`

`Router(config)#hostname R1`

`R1(config)#interface fastethernet 0/0`

`R1(config-if)#ip address 10.0.0.1 255.0.0.0`

`R1(config-if)#no shutdown`

`R1(config-if)#exit`

`R1(config)#interface serial 0/0/0`

`R1(config-if)#ip address 20.0.0.2 255.0.0.0`

`R1(config-if)#no shutdown`

`R1(config-if)#exit`

Then I went to R0 and entered these commands

`Router>enable`

`Router#configure terminal`

`Router(config)#hostname R0`

`R0(config)#interface fastethernet 0/0`

`R0(config-if)#ip address 30.0.0.1 255.0.0.0`

`R0(config-if)#no shutdown`

`R0(config-if)#exit`

`R0(config)#interface serial 0/0/0`

`R0(config-if)#ip address 20.0.0.1 255.0.0.0`

`R0(config-if)#clock rate 64000`

`R0(config-if)#bandwidth 64`

`R0(config-if)#no shutdown`

`R0(config-if)#exit`

I then went back to R1 and entered:

