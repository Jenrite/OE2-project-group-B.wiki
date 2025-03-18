![image](https://github.com/user-attachments/assets/12748235-b828-4ea5-957d-2fb137e8b97f)

First I set up my puppet directory as the lab instructs

![image](https://github.com/user-attachments/assets/e9566153-ae0c-4d0b-a711-6154ea2da92d)

Then in the manifests folder I created my .pp files

![image](https://github.com/user-attachments/assets/043be42b-4025-408f-93b4-724aba9f7050)

I wrote the install.pp script, based on the mariaDB lab documentation 

![image](https://github.com/user-attachments/assets/9b2901f0-7bcd-4075-8d5a-521bac2b8f43)

After that I updated site.pp to include the nagios script but I had a typo writing include as incude casing this error

![image](https://github.com/user-attachments/assets/c1ca4b27-702b-4126-ac01-4e41e85a26f9)

After fixing the typo the test ran fine 

![image](https://github.com/user-attachments/assets/c09e1e2a-a4bf-47df-a550-08a973572b2f)

![image](https://github.com/user-attachments/assets/384b76ae-0e6f-4d6d-b98e-41254c63e58c)

After the install.pp script was tested and functional Rueben began finished the service script

![image](https://github.com/user-attachments/assets/abaa648e-bae0-4775-9a9d-de3cf5698233)

An updated site.pp to include service

![image](https://github.com/user-attachments/assets/674d9c2a-32a7-4069-bb9a-b2d4ffe97e72)

And the agent test runs successfully

![image](https://github.com/user-attachments/assets/59ab1c5e-d7a6-41c7-bc56-f7682d0a7147)

config.pp file in nagios manifests courtesy of Ola (uncommented to work)

![image](https://github.com/user-attachments/assets/3526ee40-a1c8-4ad9-9bb9-814f281b4eb9)

This was then added to the init.pp file 

Then run ```sudo puppet agent --test``` on mgmt-b machine which creates /etc/nagios4/conf.d/ppy_hosts.cfg file

Followed up with ```sudo systemctl restart nagios4.service```

![image](https://github.com/user-attachments/assets/96191daf-8ed2-4434-b414-d20ad70a1ee5)


