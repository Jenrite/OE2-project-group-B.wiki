### create nagios user on db-b machine 

```
CREATE USER 'nagios'@'10.2.0.7' IDENTIFIED BY 'mypasswd';
GRANT SELECT ON nagiosdb.* TO 'nagios'@'10.2.0.7';
FLUSH PRIVILEGES;
```

### CHANGE BIND-ADDRESS TO 0.0.0.0 IN PUPPET TO ALLOW REMOTE CONNECTIONS

![image](https://github.com/user-attachments/assets/247c9d0d-d6f6-408e-88a0-7aca30cfe5ec)

### Check connection 

With following command `/usr/lib/nagios/plugins/check_mysql -H db-b -u nagios -p mypasswd`

### modify check command in nagios

![image](https://github.com/user-attachments/assets/57772d2e-3f31-4f72-bad8-b23be83d056d)

### confirm in nagios

![image](https://github.com/user-attachments/assets/abf921bd-1706-407b-b524-7fe92fdf6590)
