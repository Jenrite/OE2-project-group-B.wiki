![image](https://github.com/user-attachments/assets/65f60bca-bb95-4f4e-a158-aad6d6ad2835)

First I installed the packages required for the slack-nagios integration

![image](https://github.com/user-attachments/assets/7aa14863-f14f-4b63-b985-8b42657eb273)

Here is the plugin file nagios.pl within this I added two lines, which tells nagios what domain/channel in slack to send the messages to.

![image](https://github.com/user-attachments/assets/9ee17c19-af04-4299-82f3-71b060054efa)

![image](https://github.com/user-attachments/assets/f31b63fa-7e51-4fdc-9760-19debda450b9)

I implemented these commands, which alert slack whenever a condition is met.

After this I added a contact which can be added to any existing contacts/services to notify slack, this uses the alert command when the service goes in the red sending a message to our slack channel.

![image](https://github.com/user-attachments/assets/33548438-11ef-4755-9a89-a8b70f830fe8)

Ola fixed the missing shebang line: #! /usr/bin/perl which was stopping the notification system from working.
I then updated a check for storage to have a red alert when Storage goes below 99% making it send off alerts to the channel. This is proof it worked. 