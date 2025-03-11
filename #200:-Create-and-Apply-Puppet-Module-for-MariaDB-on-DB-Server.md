# mariadb install via puppet

![image](https://github.com/user-attachments/assets/6c993b65-b079-47b8-8db1-5bfe649e3c23)

initial structure setup

![image](https://github.com/user-attachments/assets/f209ceed-c606-4c54-a274-5c97ac8e750e)

content of mariadb/manifests/install.pp

![image](https://github.com/user-attachments/assets/a92e1ae6-b3df-4d4f-955d-9f3fc8f3b773)

content of mariadb/manifests/config.pp 

![image](https://github.com/user-attachments/assets/19887697-b9cc-46a2-9f3a-7327f47aff94)

content of mariadb/manifests/service.pp 

![image](https://github.com/user-attachments/assets/e36a1bb4-99a5-428b-9c8a-f7597293bf3b)

content of mariadb/manifests/init.pp

![image](https://github.com/user-attachments/assets/13bf503a-682e-4ced-b68d-7352c5ba4702)


We then run ```sudo puppet agent --server=mgmt-b --no-daemonize --verbose --onetime``` on the db server to apply the module

![image](https://github.com/user-attachments/assets/25df309b-a7aa-428d-9281-2527be88be0f)


logging in to MariaDB using the DB-b server