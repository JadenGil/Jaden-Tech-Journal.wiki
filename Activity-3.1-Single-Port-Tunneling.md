# Scenario 1:

Started an SSH Session with my cyber.local account:

![image](https://github.com/user-attachments/assets/6a8c78e0-d818-4681-87ae-9c74b6324367)

Created "Jaden" directory and added content to "index.html" and used `python3` to start the server. I curled the address and it failed:

![image](https://github.com/user-attachments/assets/5908d5e7-9204-41ba-ad09-edec90aad8bb)

***
### Deliverable 1:

![image](https://github.com/user-attachments/assets/09bc64b2-1fdc-4fca-a430-d42578523510)

***
# Scenario 2:

Let's say you don't have direct SSH access to the target but rather you have an interactive console like a reverse shell that you acquired during the process of landing a foothold on the target. Furthermore, maybe the target does not have SSH services running at all. 

We can still use the SSH client on the target to create a tunnel. In this case Kali would be the SSH server. 

Great care needs to be taken so that your target doesn't actually reach over and exploit you.

Deliverable 2:

![image](https://github.com/user-attachments/assets/144aea46-e2f9-4e08-8619-dfe9747492b3)

Step 2:

Using a root user I made a fake user that will only be able to ssh via public key



