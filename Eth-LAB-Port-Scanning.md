First Deliverable:

![image](https://github.com/JadenGil/Jaden-Tech-Journal/assets/90208715/859e6af5-df6f-4ca9-8732-b1a1dfaabf1e)

Second Deliverable:

![image](https://github.com/JadenGil/Jaden-Tech-Journal/assets/90208715/25f6d67b-afab-4574-9c48-0dcdbaff5ba4)

Third Deliverable:

So, you notice we target the file /dev/tcp/thehostip/thetcpport. Can you find this file in kali? Break out our friend google and see if you can find out what is going on. Briefly explain what you discover.

No you cannot /dev/tcp/thehostip/thetcpport is not a regular file in Kali. The kernel handles a request to open a file with a name of this form by trying to open a TCP connection to the port that is specified at the specified address.

Fourth Deliverable:

![image](https://github.com/JadenGil/Jaden-Tech-Journal/assets/90208715/8c3269d9-f5cb-4e1e-a04e-92197a8c1999)

![image](https://github.com/JadenGil/Jaden-Tech-Journal/assets/90208715/8e7cfc93-afdd-4618-b221-c1285a563b24)


Fith Deliverable:

![image](https://github.com/JadenGil/Jaden-Tech-Journal/assets/90208715/4011bf6c-6802-49e4-91f3-64080e703437)

NMAP Command used was: `sudo nmap 10.0.5.21 -p 80`


Sixth Deliverable:

What's the difference?

The difference between the two is that 10.0.5.31 gets a complete handshake before resetting and the host is not unreachable.
10.0.5.21 on the other hand is not getting a complete handshake and retests before the second acknowledgement.


Seventh Deliverable:

![image](https://github.com/JadenGil/Jaden-Tech-Journal/assets/90208715/6df6c2a4-c269-46c4-8c48-f41adeb73192)


The Script:

`#!/bin/bash`

`#This code was made by Jaden Gilmond`

`hostfile=`
`portfile=`

`if [ ! -e "$hostfile" ]; then`
	`echo "ERROR! The host file '$hostfile' was not found."`
	`exit 1`
`fi`

`if [ ! -e "$portfile" ]; then`
	`echo "ERROR! the port file '$portfile' was not found"`
	`exit 1`
`fi`
`#^ these check if the host and port files exist and if they don't then it will respond with and error and stop the script^`


`echo "host,port"`

`for host in $(cat $hostfile); do`
  `for port in $(cat $portfile); do`
	`timeout .1 bash -c "echo >dev/tcp/$host/$port" 2>/dev/null &&`
  	`echo "$host,$port"`
  `done`
`done`



