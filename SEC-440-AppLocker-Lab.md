# Installation:

Open Group Policy Management and make a new organizational unit called AppLocker:

![image](https://github.com/user-attachments/assets/f46bc11f-cff4-44ce-b0b4-a327eee8ea3d)

Then make a GPO in that OU called AppLocker:

![image](https://github.com/user-attachments/assets/f887623f-4319-4c02-b9e9-79f7b3557d4d)

Then we edit the new GPO by going to “Computer Configuration” > Policies > Windows Settings > Security Settings > Application Control Policies > Applocker

Then right-click on Executable Rules then create default rules

It should look like this:

![image](https://github.com/user-attachments/assets/afe61bdd-fd8b-4114-8ac2-04927a300e13)

Then right click where the rules are and select "Create New Rule" and when we get to permissions select "deny"

![image](https://github.com/user-attachments/assets/388187bb-7895-471d-8076-f0f236eb0c7e)

Then under conditions select "Publisher"

![image](https://github.com/user-attachments/assets/9b80ad8c-78d5-40e3-8ec6-219a06b3f80c)

Select Putty for this example:

![image](https://github.com/user-attachments/assets/759b07fe-1226-4a9a-86eb-491b04049c61)

As an exception to this rule I'll be using google chrome (I don't have internet explorer)

![image](https://github.com/user-attachments/assets/135dcc0b-083a-4bdd-961a-dc01d4ed777a)

The exceptions page should look like this:

![image](https://github.com/user-attachments/assets/dfc9605c-03a4-421a-a999-c1fea5a0cb83)

Deliverable 1:

![image](https://github.com/user-attachments/assets/7a2a524d-cc95-45f0-b08f-ac885222ea5a)

Now we want to enter "Configure Rule Enforcement":

![image](https://github.com/user-attachments/assets/c45d2674-0b48-4a75-a7f1-b6159878784f)

Now make sure the first configured box is checked and close GPO editor

![image](https://github.com/user-attachments/assets/abb46fe1-40e2-4230-bd44-8ff4c9a98c70)

***
# Part 2


For part 2 we will want to open "Services" and we want to start application identity:

![image](https://github.com/user-attachments/assets/e9b49a05-6f67-40ec-b216-92e106b36f78)

