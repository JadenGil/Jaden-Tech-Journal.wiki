# Configuring VyOS:

Before entering the machines make sure to set the interfaces by right-clicking on the VM and selecting "edit settings". From here you can select "ADD NEW DEVICE" and under the 'Network' tab of this menu select "Network Adapter". There should now be three network adapters and they should be set as WAN, LAN, and OPT respectively. Do this on both VyOS VMs and you should be good to enter the VMs.

Enter configuration mode by typing `config` in the terminal.

Once in configuration mode use the command `show int` to make sure all of the network adapters are available. It should look something like this at first:

![image](https://github.com/user-attachments/assets/6180b0af-b6a4-4b5f-966a-ebc39b1eae02)

There won't be any IP addresses on the interfaces yet, to set those you'll want to use the command `set interfaces ethernet eth(# Here) address x.x.x.x/subnet_goes_here`

Once that is done on all three interfaces on both machines it should look something like this when using `show int`:

![image](https://github.com/user-attachments/assets/31c44eaa-0a85-49e1-9172-88aee47771b5)

**Don't forget to type `commit` and `save` after doing this or none of that will save**

***
# Setting Static Route on VyOS:

To configure the static route you'll want to be in configuration mode and type the following into the command line: `set protocols static route 0.0.0.0/0 next-hop <address>`

It is also important to set the DNS server which can be done in configuration mode by typing `set system name-server <address>` into the command line followed by `set service DNS forwarding allow-from 10.0.5.0/24` and `set service dns forwarding listen-address 10.0.5.2` and `set dns forwarding system`

Now you should make sure to configure the NAT source rule using the following commands:

`set nat source rule 10 outbound-interface eth0`

`set nat source rule 10 source address 10.0.5.2`

`set nat source rule 10 translation address masquerade` 

***REMEMBER `commit` and `save` THIS SHOULD BE DONE ON BOTH VYOS VMS!!***

You should now be able to ping google.com by name and not just 8.8.8.8

![image](https://github.com/user-attachments/assets/73439241-5a55-489f-aca6-daa330cc4a87)


***
# Setting up Xubuntu LAN and WAN


***
# Setting up Web01:

