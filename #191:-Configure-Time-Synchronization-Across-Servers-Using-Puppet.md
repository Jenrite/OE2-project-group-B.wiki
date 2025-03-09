# Configure Time Synchronization Across Servers Using Puppet


![image](https://github.com/user-attachments/assets/36327d75-5c85-4a19-bf0f-dcdf8a8cf02d)

Creating file path for NTP with a init.pp file placed in the manifests folder

![image](https://github.com/user-attachments/assets/416c163c-3edf-4ac2-813e-ecf21338877d)

The init.pp file's content's the hostname for the management VM is updated from the placeholder in the lab

![image](https://github.com/user-attachments/assets/ee213103-2fd7-47fa-9e38-feadabf82346)

The ntp config file, contains the code from the same file in [github](https://github.com/OlayinkaOP/OE2)


![image](https://github.com/user-attachments/assets/6eae03d9-ee95-481e-826a-a1654d21bbde)

Updating site.pp so our other VMs install ntp_service

![image](https://github.com/user-attachments/assets/322bbfd9-370c-4b61-aec3-96b85e54da53)

Using `sudo puppet agent --server=mgmt-b --no-daemonize --verbose --onetime` to apply the module, I carried this out for all VMs 

![image](https://github.com/user-attachments/assets/2f519497-46a6-423a-9190-e0928c838b64)
![image](https://github.com/user-attachments/assets/f3f71e33-3040-4af7-91d1-82f305da9357)

NTP service running on both mgmt & apps VMs

![image](https://github.com/user-attachments/assets/9d35518e-0eb9-4cb3-8a6b-8a2a41f0103d)

Sync with NTP server
