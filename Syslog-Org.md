Started by connecting mgmt01 to lan before booting

![image](https://github.com/JadenGil/Jaden-Tech-Journal/assets/90208715/9c227ca3-5dd0-4fe8-9e57-65cd8c676f88)

When setting up the internet the following steps **NEED** to be followed or the internet on MGMT01 ***WILL NOT WORK***

`configure`
`set nat source rule 10 description "ENTER_DESCRIPTION"`

`set nat source rule 10 outbound-interface eth0`

`set nat source rule 10 source address 172.16.150.0/24`

`set nat source rule 10 translation address masquerade`

`commit`

`save`

Followed by

`set service dns forwarding listen-address 172.16.150.2`

`set service dns forwarding allow-from 172.16.150.0/24`

***

Deliverable 1:

![image](https://github.com/JadenGil/Jaden-Tech-Journal/assets/90208715/c7c978fb-478b-40e1-9a7a-9e4325bf6c4d)


![image](https://github.com/JadenGil/Jaden-Tech-Journal/assets/90208715/13905a47-0945-47b9-895c-59f0fe85eb94)

The problem that I was having here (getting to SSH into log from mgmt1) was somewhat buried but very obvious. I the future I need to make sure that the subnet mask is ***PROPERLY*** set and it should be the first thing to check before wasting any time since I had logs subnet mask set to /16 and not /29 I have no clue how this occurred and how I didn't think to check this even sooner. 

***

Deliverable 2:

![image](https://github.com/JadenGil/Jaden-Tech-Journal/assets/90208715/1f7b3e18-069c-4d38-a05d-6f9de33a5c38)


![image](https://github.com/JadenGil/Jaden-Tech-Journal/assets/90208715/f50796ab-e72d-49bb-819e-8292b4312359)

***
Deliverable 3:

***

Deliverable 4:

![image](https://github.com/JadenGil/Jaden-Tech-Journal/assets/90208715/50898fa0-48e5-4037-8539-436568b7abbf)



