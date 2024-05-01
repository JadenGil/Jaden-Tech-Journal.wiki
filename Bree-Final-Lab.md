## Getting Started:

To start off I take the same steps I do in most other labs and use `nslookup` command to get the address for bree's website

![image](https://github.com/JadenGil/Jaden-Tech-Journal/assets/90208715/504e3caf-b9be-4243-97dc-8ea9c3f55952)

I then used nmap to check the open ports

![image](https://github.com/JadenGil/Jaden-Tech-Journal/assets/90208715/e68cb41a-150f-4da3-983d-2c853b307e82)

The open ports are 22 and 80

After checking the open ports I used the `dirb` command to see if there was anything I was missing and discovered some new directories on the IP address. The ones that stood out the most were "lib", "modules", and "install"

![image](https://github.com/JadenGil/Jaden-Tech-Journal/assets/90208715/4f936383-9e90-4df7-b7fa-0a56c804b284)

lib directory:

![image](https://github.com/JadenGil/Jaden-Tech-Journal/assets/90208715/42a0530b-b583-4575-b25b-daeea8341334)

There is lots of potential information to be found here but it's nothing super important at the moment

modules directory:

![image](https://github.com/JadenGil/Jaden-Tech-Journal/assets/90208715/7a2307fe-2a81-41f8-b8c6-5c58a4adeea9)

There is a lot less in this directory but the folder "cockpit" stands out among everything 