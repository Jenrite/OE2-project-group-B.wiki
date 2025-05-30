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

Create SSH module

ssh/

manifests/init.pp

files/

init.pp

```

class ssh {

  package { 'openssh-server':
    ensure => installed,
  }

  service { 'sshd':
    ensure     => running,
    enable     => true,
    hasrestart => true,
    hasstatus  => true,
    require    => Package['openssh-server'],
  }

  file { '/etc/ssh/sshd_config':
    ensure  => file,
    owner   => 'root',
    group   => 'root',
    mode    => '0600',
    source  => 'puppet:///modules/ssh/sshd_config',
    require => Package['openssh-server'],
    notify  => Service['sshd'],
  }
}
```

Copy sshd_config file to module files directory and edit these lines:

![image](https://github.com/user-attachments/assets/845c9b5c-eb0a-4cd4-b14a-59bab11846bb)

edit permissions of copy `sudo chmod -R 0644 /etc/puppetlabs/code/modules/ssh/files/sshd_config`

after applyin gmodule to backup-b. I tried sshing in. I tested the 30sec LoginGraceTime by waiting 30sec and attempting login:

![image](https://github.com/user-attachments/assets/acf4076e-5fcf-4a0b-b8b8-d2a2e22346b9)

It failed so config is being applied.

Applied to all machines in site.pp

## ssh hardening and fail2ban is now applied to all machines and managed via puppet

Add nagios to adm group `sudo usermod -aG adm nagios`

Add these lines to nagios module manifests/config.pp

```
nagios_command { "check_ssh_failed_logins":
        ensure      => present,
        command_line => "/lib/nagios/plugins/check_log -F /var/log/auth.log -O /var/lib/nagios/auth.log.offset -q 'Failed password for'",
}

nagios_service { "ssh_failed_login_attempts":
        ensure => present,
        hostgroup_name => "my_ssh_servers",
        service_description => 'SSH Failed Login Attempts',
        check_command => 'check_ssh_failed_logins',
        check_interval => 5,
        retry_interval => 1,
        max_check_attempts => 3,
        notification_interval => 30,
        notification_options => "w,u,c",
        notification_period => '24x7',
        contacts => "slackgroup",
}
```

Confirm command works with `sudo -u nagios /lib/nagios/plugins/check_log -F /var/log/auth.log -O /var/lib/nagios/auth.log.offset -q 'Failed password for'`

Attempt to login to mgmt-b with wrong password then run again, we should see some new entries.


