To begin I logged into mysql and made 2 new users with full privileges (for now)

![image](https://github.com/user-attachments/assets/9e826787-72c2-4334-821b-65dbd8cbe860)

Updated the UFW Firewall rules:

![image](https://github.com/user-attachments/assets/90f0645f-10e0-417a-b135-60106180e8dd)

Normally I'd need to install python3 with `sudo apt-get python3` but the Kali box I'm using already has it installed

![image](https://github.com/user-attachments/assets/77b13c14-c6ff-40fd-a681-0085fd6f8de1)

Intalling python3 addons:

```
apt-get install python3-pip
apt-get install python3.12-venv
```

Made a directory on the desktop called "project"

![image](https://github.com/user-attachments/assets/52f0b9ef-249a-4e77-bf3f-18cb1787758c)

Create a virtual environment:

![image](https://github.com/user-attachments/assets/ae7ecf4d-3189-49f0-a8c4-be46be6483ad)

Install flask:

![image](https://github.com/user-attachments/assets/e0580e22-4366-47a7-a34b-1d92d3a6ce60)

Make a directory for flask:

![image](https://github.com/user-attachments/assets/4a7ae001-8431-4a53-a160-8fa150fdd6af)


Install the following:

```
pip install flask-mysql
pip install cryptography
```


