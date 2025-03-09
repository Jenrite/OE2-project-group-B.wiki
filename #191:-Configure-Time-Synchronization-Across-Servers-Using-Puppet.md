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


