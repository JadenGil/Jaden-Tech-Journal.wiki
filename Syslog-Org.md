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


***

Deliverable 2:

![image](https://github.com/JadenGil/Jaden-Tech-Journal/assets/90208715/f50796ab-e72d-49bb-819e-8292b4312359)

***



