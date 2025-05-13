Log into Storage Server

Change password, stored in my teams

Create directories for each machine we are backing up.

Generate SSH key pair on mgmt-b: `ssh-keygen -t rsa -b 4096 -C "mcarrl1@student.op.ac.nz"`

Add public key to authorized keys file in backup server (storage server provided by Ola, not machine named backup) `cat ~/.ssh/id_rsa.pub | ssh group-b@20.40.64.18 "cat >> ~/.ssh/authorized_keys"`

The try to ssh into the offsite server from mgmt. Should not be prompted for password.

Initial files to be backed up:

1. on mgmt: 
puppetlabs/
 
2. on app: 
/var/www/owncloud/
/etc/apache2/sites-available/owncloud.conf
 
3. on db: 
some kind of sql dump?
 
4. on backup: 
/var/lib/grafana/grafana.db

### create puppet module for script distribution and cron job scheduling

backup/
├── files/
│   ├── backup_mgmt.sh
├── manifests/
    └── init.pp

### MGMT node backups

init.pp contents:

![image](https://github.com/user-attachments/assets/986149f7-462a-47a7-8584-f330627c1884)

backup_mgmt.sh contents:

![image](https://github.com/user-attachments/assets/cf85807e-50db-4fe7-b355-965853aa6dd5)

we also need to `include backup` in site.pp file under mgmt node

We are now backing up puppetlabs directory every 2 hours to the mgmt directory on storage machine.

Changed init.pp hour value for cron jobs to 4

### Apps node backups

#### Firstly we need to create passwordless ssh from apps to storage server

Follow steps above to do this

add `include backup` in site.pp file under apps node

backup_apps.sh script

![image](https://github.com/user-attachments/assets/44185f09-1d16-47dc-ba8d-8234d6883d73)

Edit init.pp file and add logic to copy relevant script to apps

![image](https://github.com/user-attachments/assets/b12918d3-7120-4908-8f53-0198881685d4)

I have now edited the init.pp file so that the jobs per machine are scheduled in a staggered manner:

![image](https://github.com/user-attachments/assets/663a9523-5d2d-4f73-b425-a5a9cb26bc1c)

I have also repeated the above process for passwordless SSH for all machines so when backups need added from them it is possible

### Restore Methodology

use rsync from backup machine, test first by copying to same machine again, be reserved in backup, only files/directories that are required. See above rsync commands for an idea of what to run, there is no script as restoring is ticket specific 
