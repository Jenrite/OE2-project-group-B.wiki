### Investigation of Error

The notifications informed me that the error is on machine backup-b. Upon checking the service with `sudo systemctl status nagios-nrpe-server.service` I saw that the service was disallowed from accessing port 5666. 

### Reasons

Its possible that the nrpe.cfg file allowed hosts was altered or that the firewall had port 5666 rules changed. 

### Fix

To fix this I first did a `sudo puppet agent --test` to ensure that all files were in the correct state without laborious checking. I checked the service again and it was still unable to get through port 5666. So I adjusted ufw rules with `sudo ufw allow 5666/tcp`. Then on rechecking the service I got this: 

![image](https://github.com/user-attachments/assets/ac288ae1-8e0e-4c3f-9f89-e7bcd0ff921b)

The system is now running as intended. 

To check that the mgmt-b server can run the proper check commands:

![image](https://github.com/user-attachments/assets/ef21c05e-b465-4d7f-8621-3a44c86c1edb)