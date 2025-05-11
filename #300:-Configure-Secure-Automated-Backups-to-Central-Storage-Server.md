### Log into Storage Server

Change password, stored in my teams

Generate SSH key pair on mgmt-b: `ssh-keygen -t rsa -b 4096 -C "mcarrl1@student.op.ac.nz"`

Add public key to authorized keys file in backup server (storage server provided by Ola, not machine named backup) `cat ~/.ssh/id_rsa.pub | ssh group-b@20.40.64.18 "cat >> ~/.ssh/authorized_keys"`

The try to ssh into the offsite server from mgmt. Should not be prompted for password.

Now I need to identify files/directories on each system that need to be copied over.

