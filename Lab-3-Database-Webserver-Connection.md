To begin I logged into mysql and made 2 new users with full privileges (for now)

![image](https://github.com/user-attachments/assets/63d8de2c-a7c7-4c33-a68e-d713d2d183ae)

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

now before moving on we need to make a directory called "static", "js" that is in the static dir, and "templates" which is in the flask dir. It should look something like this at first:

![image](https://github.com/user-attachments/assets/af163495-b6b0-4dde-a1fb-86afcfc004ec)


***
# Creating app.py

I made app.py using `sudo nano app.py` and it should look something like this:

![image](https://github.com/user-attachments/assets/29bc71fd-a1b4-4d76-a820-a6b4e068bcf9)

***
# Creating button.html

Button.html will be in the templates directory and should look something like this:

![image](https://github.com/user-attachments/assets/097c28fb-34a9-4593-909f-1e3e98b0ebea)

***
# Creating button.js

Button.js should be in the static/js/ directory and it should look something like this:

![image](https://github.com/user-attachments/assets/f8d070aa-791c-4e4d-b94b-5dfbdee17d1f)

***
# Running the server

To run the server we need to enter the following:

```
export FLASK_APP=app.py
flask run --host=0.0.0.0
```

The output should look like this:

![image](https://github.com/user-attachments/assets/127cba58-06f7-4dde-9294-db4c31914162)

going to 127.0.0.1 will take you to this page:

![image](https://github.com/user-attachments/assets/2924ef7a-fef7-4bfe-acb1-9facabaf6335)

Deliverable Test Connection:

![image](https://github.com/user-attachments/assets/5531d755-206e-4edf-84a5-0f25113dadb4)
