Booted up Fs01 and made sure to change and document its new password.
Used the "sconfig" command to set the Hostname to "FS01-jaden" and restarted the machine to apply the change.
Selecting option 1 allowed me to join the domain. when it asked for my domain I entered jaden.local and for an authorized domain user I entered jaden\administrator and I changed the computer name to fs01-jaden and reset the server. 
I then logged in on FS01-jaden as jaden\administrator
I then added fs01-jaden to all servers
I used ADDS to create 4 new OU's (SYS-255, Computers, Users to store Alice and Bob, and Groups which holds the Sales-Users group)
I then added fs01-jaden to the Sales-Users group and used netsh to add fs01-jaden to File Server Resource Manager
