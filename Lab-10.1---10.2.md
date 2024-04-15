### Recreating program:

![image](https://github.com/JadenGil/Jaden-Tech-Journal/assets/90208715/a5583e5f-e1bc-4ea3-91cd-d9d6d067c9e2)

### Ownership of user file:

![image](https://github.com/JadenGil/Jaden-Tech-Journal/assets/90208715/07b317cc-ac50-4428-8766-2117644b6224)

### Finding other suid commands:

by using the command `find / -perm -u=s -type f 2>/dev/null` it'll give you a list of all of kalis other suid commands as you can see in the screenshot below

![image](https://github.com/JadenGil/Jaden-Tech-Journal/assets/90208715/cf51d1a6-2d7c-47fa-afb3-7c88bb4f81e5)

### Writable files:

To find writable files use the command `find / -perm /o=w | grep less` if you do not add anything to grep for afterwards it'll give you literally all of the writeable files and there are thousands so only use this if you are looking for something specific put ` grep | "yourword` in this case I just used less:

![image](https://github.com/JadenGil/Jaden-Tech-Journal/assets/90208715/411aad6e-730a-430a-822d-150143ea4f70)