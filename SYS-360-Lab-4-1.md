### Creating a volume and connecting to the Lab:

To start this lab we will be going to the EC2 section of AWS like usual but this time there is a pre-made lab machine in the instances tab so we need to start by creating a new EBS Volume.

To do this select "Volumes" in the side menu then "Create Volume"

![image](https://github.com/user-attachments/assets/e2c6d917-a08c-433b-964a-fad44238fc11)

The volume settings should be the following:

![image](https://github.com/user-attachments/assets/8372d59b-bb92-447a-a1d8-474b8afb0dde)

Then we can select "create volume" and the volume will be made

Deliverable 1:

![image](https://github.com/user-attachments/assets/50f8af04-04ee-4dac-8097-95ed956fa2dc)

Then we want to attach this new volume which we can do by going to the "actions" menu and selecting "attach volume" then on the next page we will want to make sure the settings are the following:

![image](https://github.com/user-attachments/assets/c95066aa-ed3d-4370-907f-ec4cbbd1712d)

Then select "attach volume"

Deliverable 2:

![image](https://github.com/user-attachments/assets/03a51673-067c-47f9-bb1c-5e42c51b6a85)

Now we can go back to the "instances" tab and connect to the Lab machine.

![image](https://github.com/user-attachments/assets/5f90bfdb-3b49-4133-a659-8a59151eb39a)

Select "Connect using EC2 Instance Connect"

![image](https://github.com/user-attachments/assets/7950a26c-9bad-4a3d-9611-bcdcb2b20c9e)

***
### Creating and Configuring a File System:

Once connected to the lab machine run `df -h` and the output should look like this:

![image](https://github.com/user-attachments/assets/3c6a1c76-82b3-42c2-bbb0-00d15b0edf24)

We won't see the volume that we have created yet because we haven't made a file system on it or mounted the drive yet.

To make an ext3 file system we will want to use the command in this screenshot:

![image](https://github.com/user-attachments/assets/087ab0d2-85f2-4b12-8a0c-d630328304d8)

With that done we now need to make a directory for mounting the new volume and we'll want to mount it which can be done by running the commands in this screenshot:

![image](https://github.com/user-attachments/assets/b88dda60-22c5-4e77-9e7e-0e26ade4ee73)

We also want to make sure that the Linux instance mounts this volume whenever the instance is started which is done by using the following echo command:

![image](https://github.com/user-attachments/assets/66e036ee-182c-4489-bcc5-acba871cc812)

Deliverable 3:

![image](https://github.com/user-attachments/assets/cea005c0-3ee0-47b1-8fe8-7ce8e9d1a1e9)

Now when we run `df -h` we will see our volume on the list:

![image](https://github.com/user-attachments/assets/532fb207-2577-4025-93e2-a4ab6d186b91)

Now we can add files to the new directory:

![image](https://github.com/user-attachments/assets/c1481fd8-f17d-4ad6-bc18-c32f956bb912)

***
### Creating EBS Snapshot:

Back in the EC2 menu we want to create a snapshot by following the steps in this snapshot:

![image](https://github.com/user-attachments/assets/b1ab050b-3664-468a-82df-85514aaaa89a)

Now on the snapshot page, we will want to add a tag with the following settings and create the snapshot:

![image](https://github.com/user-attachments/assets/7e71b5bf-7e44-4779-af49-771f9fbb848a)

You will now see the snapshot that was just made

Deliverable 5:

![image](https://github.com/user-attachments/assets/ac655a8f-503c-42ce-9bad-48db583edee0)

Now we will want to go ahead and delete the file we made previously:

![image](https://github.com/user-attachments/assets/c9912adf-c320-45e1-aaf2-d5612b646d08)

***
### Restoring with the Snapshot:

To restore things on our machine we will want to go back to our snapshots and do the following:

![image](https://github.com/user-attachments/assets/3e2cdd5b-5ada-4dfc-9f5a-b810df9cb66f)

Then we want to make a tag with the settings you see in the screenshot:

![image](https://github.com/user-attachments/assets/692e117e-739b-4f0e-a84f-3df5a3bfbf4a)

Then we want to go to the volumes tab again and attach the volume:

![image](https://github.com/user-attachments/assets/3534a0ee-a193-44f3-b852-845f39c475c7)

In the attached volume page we want the following settings:

![image](https://github.com/user-attachments/assets/4aff815f-4e29-4da8-a625-5d41f6acef29)

Now we can restore the file with the following commands

Deliverable 6:

![image](https://github.com/user-attachments/assets/28c420cb-ec39-4386-97fb-d64eeadd1ee5)

