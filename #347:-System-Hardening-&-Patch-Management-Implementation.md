### create fail2ban module directories and files

fail2ban/

manifests/init.pp

files/

templates/jail.local.erb

init.pp file:

```
class fail2ban {

  package { 'fail2ban':
    ensure => installed,
  }

  file { '/etc/fail2ban/jail.local':
    ensure  => file,
    content => template('fail2ban/jail.local.erb'),
    owner   => 'root',
    group   => 'root',
    mode    => '0644',
    notify  => Service['fail2ban'],
  }

  service { 'fail2ban':
    ensure => running,
    enable => true,
  }

  service { 'ssh':
    ensure => running,
    enable => true,
  }
}
```

jail.local.erb file

```
[sshd]
enabled = true
port    = ssh
logpath = %(sshd_log)s
backend = systemd
maxretry = 4
bantime  = 1800
findtime = 900
```

Then add to site.pp file on all machines and run puppet agent --test

### Testing

from db-b, ssh into mgmt-b to prove it works. Then retry 4 times so get added to fail2ban ban list for 30mins. I should get 5 total attempts with 4 passwords retries.

![image](https://github.com/user-attachments/assets/97815421-53b1-4352-869c-d2c7a04bee3d)

![image](https://github.com/user-attachments/assets/99ae53ce-212a-4558-b1ca-292eb5b48e7e)

fail2ban service running after catalog applied from puppet:

![image](https://github.com/user-attachments/assets/da8b7c2d-235c-4a40-b0a1-1336dbaf901f)

## SSH Hardening

Copy sshd_config file not module files directory and edit these lines:

![image](https://github.com/user-attachments/assets/845c9b5c-eb0a-4cd4-b14a-59bab11846bb)

