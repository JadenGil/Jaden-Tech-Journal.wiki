Before starting any of the machines I made sure to change the network connection from WAN to LAN

I then changed the IP addresses to the following:
10.0.5.90- Controller
10.0.5.91- Ansible01
10.0.5.92- Ansible02

I achieved this on controller by changing the yaml config file to the following:

![hostname](https://user-images.githubusercontent.com/90208715/221445309-fde60d2f-ff74-429b-9d66-9d01c3e94667.jpg)

And I changed the hostname on controller to "controller01-jaden" by using "`sudo hostnamectl set-hostname controller01-jaden`"

I used Nmtui on both ansible machines to set the IP and the search zones and both work as they should

I then created 4 users
jaden and deployer on controller
and deployer on both ansible machines

Controller user add method:
`sudo useradd user`
`sudo passwd user`
_change the password_
`sudo usermod -aG sudo user`
This creates a password protected user and gives them sudo privilages

Ansible user add method:
`sudo useradd user`
`sudo passwd user`
_change the password_
`sudo usermod -aG wheel user`
This creates a password protected user and gives them sudo privilages

