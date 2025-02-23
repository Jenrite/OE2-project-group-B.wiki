# CHANGE HOSTNAMES + PROMPTS
```
sudo hostnamectl set-hostname HOSTNAME
exec bash
```
For other servers change `HOSTNAME` accordingly. The `exec bash` command updates shell prompt.

Example for Management Server:
```
sudo hostnamectl set-hostname mgmt-b
exec bash
```
