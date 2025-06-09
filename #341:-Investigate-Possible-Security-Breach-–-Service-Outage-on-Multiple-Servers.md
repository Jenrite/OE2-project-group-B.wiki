## Apps-b

ERROR MSG THROUGH SLACK:

apps-b/Root File System is CRITICAL: DISK CRITICAL - free space: /var/tmp 0 MB (0% inode=96%):

### Impact 

Seems to be no free space on apps-b machine. Upon navigating to owncloud service I see that it is not possible to connect. Even though apache2 service is up.

![image](https://github.com/user-attachments/assets/65d6bac2-076a-4c94-ad16-697e36da4836)

### Detection 

Initially I ran `df -h` to see what space has been used up

![image](https://github.com/user-attachments/assets/d5d05834-3df5-4a53-a1b6-cbcf5a661796)

I then looked for processes that were out of the ordinary.

![image](https://github.com/user-attachments/assets/d9917b2c-b54d-4317-9a00-68e4db41b26e)

Instantly I saw two maliciously named scripts running on apps-b. 

### Resolution Steps

#### Script Investigation:

##### sim_disk_attack.sh 

```
mkdir -p /var/tmp/diskbomb
while true; do
    dd if=/dev/urandom of=/var/tmp/diskbomb/file_$(date +%s).bin bs=10M count=10 oflag=direct status=none
    sleep 1
done
```

Writes random data to /var/tmp/diskbomb/. If I delete the script and then the directory containing malicious data. This will be solved. 

Script deletion and delete malicious directory:

![image](https://github.com/user-attachments/assets/f104c9c1-6658-4413-80b5-149365bbc384)

Lastly, kill process for sim_disk_attack.sh:

![image](https://github.com/user-attachments/assets/62c20ae5-b02a-41f2-b626-d805c802d03f)

##### sim_mariadb_attack.sh 

Initially I had trouble navigating to the malicious script:

![image](https://github.com/user-attachments/assets/e6189f1f-3def-4872-8f39-b73d95d2730e)

It is possible the attacker ran the script and then deleted it. So the processes associated are still running but the script no longer exists in the file system, just in memory.

![image](https://github.com/user-attachments/assets/da8d16b5-a38f-45b3-b77b-95d8ba995655)

This shows that it has been deleted. So we kill the process immediately.

Upon checking file system space:

![image](https://github.com/user-attachments/assets/8a78c9a1-54ef-47a9-a619-eae477b7ef6a)

Much Better!

## Db-b

ERROR MSG THROUGH SLACK:

db-b/Root File System is CRITICAL: DISK CRITICAL - free space: /var/tmp 0 MB (0% inode=96%):

db-b/DB Servers is CRITICAL: Cant connect to MySQL server on db-b:3306 (111)

### Impact

MySQL Service is down:

![image](https://github.com/user-attachments/assets/48f5406e-8814-4357-b7b8-e4d659c5af59)

No Free Disk Space:

![image](https://github.com/user-attachments/assets/97688d25-cf74-4709-a2b1-5ffd333c2824)

`pstree -p` shows:

![image](https://github.com/user-attachments/assets/33aec342-07ad-4a18-a61e-15a31c59e3a3)

So possibly same scripts as apps-b running on db-b:

![image](https://github.com/user-attachments/assets/9c49f6c9-095d-4f29-92fd-d0d4d937d07a)

![image](https://github.com/user-attachments/assets/4973498c-f18f-453b-9104-552316f5e896)

We can actually view the sim_mariadb_attack.sh script on this machine:

```
#!/bin/bash
MARIADB_DIR="/var/lib/mysql"

while true; do
  if systemctl is-active --quiet mariadb; then
    echo "[*] Locking MariaDB directory..."
    chmod -R 000 "$MARIADB_DIR" 2>/dev/null
    systemctl restart mariadb
  fi
  sleep 60  # Pause to avoid excessive load/logs
done
```

Delete scripts, diskbomb directories, kill processes:

![image](https://github.com/user-attachments/assets/47821804-05dd-457c-b183-c15159bbae34)

We now have the correct free space:

![image](https://github.com/user-attachments/assets/75dc7dfa-56a3-400f-889f-5348650d1b93)

Now to fix MySQL DB as it is still not running. The sim_mariadb_attack.sh script changes the permissions of the mysql directory so the service cannot be started. Now that the attack is no longer running I can fix the permissions and restart the service.

![image](https://github.com/user-attachments/assets/df527768-3d4b-47c1-8504-d63c58f62cca)

### Owncloud running confirmation and Nagios Errors no longer present

![image](https://github.com/user-attachments/assets/4dc9c8b2-eb37-46a1-aef3-7de70031857d)

![image](https://github.com/user-attachments/assets/eabbdf93-edc4-47b5-ae8f-8ea948c74684)

However when I try to log in to owncloud as admin i get this issue:

![image](https://github.com/user-attachments/assets/3d4e018e-83c4-40be-a346-ed67554fcfc3)

Configured wrong owner and permissions when fixing attack. Fix:

```
sudo chown -R www-data:www-data /var/www/owncloud/
sudo find /var/www/owncloud/ -type d -exec chmod 755 {} \;
sudo find /var/www/owncloud/ -type f -exec chmod 640 {} \;
```

Can now log in as admin.

![image](https://github.com/user-attachments/assets/51c6cfb7-3cb0-4b65-b5bf-4f9b85b4a1ff)

## Tidy Up

### Time

Started at approx 8:15. Finish at approx 10:30. Time taken until all bug fixes and permissions issues resolved: 2.25hr. Response time is acceptable. Note that the security breaches were cleaned up promptly, rest of working time is documentation and minor, non-crucial fixes.

### Lessons Learned

Nagios monitoring and Slack notifications work as expected, however do not provide a comprehensive explanation of error specifics. Need to develop monitoring to cover deeper issues.

Monitor Long-Running Processes: Attack scripts in background. Implement process auditing and alerts for unusual or long-running processes.

Deleted Files Can Still Run: Scripts were deleted but remained active.

Permission Abuse is Disruptive: The attack used chmod 000 to break services.

Suspicious scripts were placed in /usr/local/bin/tmp/ unnoticed. 

### Correspondence with Affected Parties

All correspondence done via ticket handling. 