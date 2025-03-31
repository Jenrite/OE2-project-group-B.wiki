# Updating db3 ubuntu server from 20.04 to 24.04 with a In-Place upgrade
This is a report on how I carried out a system upgrade from ubuntu server 20.04 to 24.04.
I used a VM cloned from the real live db3 VMs so it is as close as possible to the real thing, making the results of this update very accurate to the actual process we will carry out.
### Cloning the VM
1. I created a snapshot of the DB3 docker VM I wanted to clone, This is done by going to disks and clicking the main OS disk then creating a snapshot

![image](https://github.com/user-attachments/assets/f70f4b96-8fff-4d88-a9b3-e1ce8e77642b)

2. Once the snapshot has successfully been created you go on it & click create VM Image to create your image that we can create a VM from

![image](https://github.com/user-attachments/assets/0743872c-6615-483c-828a-ed3cdf6cff13)

3. Once that is done simply create the VM and make sure SSH is enabled and To use a username and password rather than key pair when reviewing it

![image](https://github.com/user-attachments/assets/3f70fe4c-a5a1-4786-af4b-8b3061311fb7)

4. Use the public IP found in the overview of your new VM to connect via SSH

![{EE1B9A4C-92BF-4CEC-B105-107F34A67053}](https://github.com/user-attachments/assets/2336998f-5a8d-45a5-8da1-7feea64feaed)

### The update
OS: Ubuntu 20.04.6 LTS
Services running:
We'll return to this once the update is carried out to make sure that the services we need are consistent

![{3570627B-F5DA-41EE-90A0-2EA72EEBD982}](https://github.com/user-attachments/assets/76caf8bd-c9b9-4eb1-934e-13ba9d6be312)

![{A9B71F92-7A2F-4574-B24A-D65615E8B8A6}](https://github.com/user-attachments/assets/ceb56a1a-75fd-4caf-86f0-d1cb7e1b7e35)

## The upgrade
For this upgrade I'll be following this guide https://help.ubuntu.com/community/JammyUpgrades
We check the /etc/update-manager/release-upgrades file to make sure when we run the upgrade command it is set to LTS (long term support)

![{C8FB52E5-0251-45F4-A5BB-6DF8EE73EC8A}](https://github.com/user-attachments/assets/9fb8ff1e-21c0-4c2a-b5ee-8887e2221815)

As you can see it is set to lts 

Now we should update all our packages before we update the system
```sudo apt update && sudo apt upgrade && sudo apt dist-upgrade```

Run the command ```sudo do-release-upgrade``` 

![{E459F18D-B89E-4D83-AEA5-33199A4D1ABC}](https://github.com/user-attachments/assets/e8e7ecdd-fc8f-4d42-8222-360fe0487c2a)

Select y, the daemon on port 1022 is so we can reconnect if the ssh connection is broken during the update, Press enter when prompted

![{9993CC02-25DD-4B82-BB12-3E994E01E9CE}](https://github.com/user-attachments/assets/d9a78e95-b827-4c68-81fa-6f1e1469debb)

Here we enter y to continue, My update took roughly 5 minutes.
When asked if you want to update the sudoers or nrpe packages use N to no make any changes to them
Continue with Yes for automatically restarting docker and continue with the locally installed selections for the other pink installation gui
Once this is done, you will be prompted to delete all packages which are now deprecated, once that is done the server will restart and part 2 of the installation begins.
We can confirm that the upgrade was successful by checking the version when you've logged in after the restart.

![{306856F3-FFC1-4B47-B2F8-87BC32D9EC30}](https://github.com/user-attachments/assets/af319302-93db-4c10-8e05-edd2a60d7234)

## In place upgrade Part 2




