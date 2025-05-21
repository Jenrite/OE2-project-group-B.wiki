### Adjusting db backup configuration from ticket no.300

Adjust init.pp file so only 1 cron job at 0200 is created for the daily backups for db-b

Adjust backup_db.sh script to maintain full daily backup retention 

![image](https://github.com/user-attachments/assets/763e3ea3-7b3c-49b5-a10d-bdbfb6ef0b08)

### Current state

I have a script managed by puppet called backup_db_full.sh, this is run every Sunday at 0200. The uses mysqldump to do a full backup every week. I need to add daily backups next. mysqldump does not support incremental backups. I cannot use mariabackup to do incremental backups as it is incompatible with the full backups created by mysqlbackup. 

#### Options

1. Convert full backups to mariabackup (time consuming, requires removing existing infrastructure)

2. Create daily backups with mysqlbackup (easy, infrastructure exists, will effectively to a full backup daily, requires lots of storage)

Opted for option 2 as ticket does not require incremental backups. I have two scripts which effectively do the same thing, one is weekly backups with a 3 week retention, and one is daily backups with a 7 day retention. Cron jobs run these appropriately. 

### Restoration of DB

Copy correct dump file to db machine

![image](https://github.com/user-attachments/assets/ccc9f3d4-a8ad-44de-bd97-ef74c284bb24)

Stop Apache2 service as its connected to db `sudo systemctl stop apache2` on apps machine

restore with `sudo mysql -u root < ~/backupFileName.sql`

Note that this restores all databases, cannot specify databases. 

![image](https://github.com/user-attachments/assets/a0c3b845-96ce-48e7-ac32-c0d45b69e335)

Restore Completed 