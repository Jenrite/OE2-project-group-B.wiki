Add more hosts to /etc/puppetlabs/code/modules/nagios/manifests/config.pp

![image](https://github.com/user-attachments/assets/5bb8c5f5-47e7-4ab3-9ea2-31fcbcd93e60)

Then run ```sudo puppet agent --test``` and ```sudo systemctl restart nagios4.service```

This applies the current config.pp file (also deletes any legacy hosts etc)