### Add occ command to path for script accessibility

Impossible as it is php script not an executable, instead make an alias and then make alias persistent:
```
echo "alias occ='sudo -u www-data php /var/www/owncloud/occ'" >> ~/.zshrc

source ~/.zshrc
```

Now a command like `occ user:list` works. This is important for the scripts readability in the puppet module I am making.

### Module structure creation

Create file structure. Run from modules directory

```
# Create the required directories
mkdir -p owncloud_users/{manifests,files,templates}

# Create the required files
touch owncloud_users/manifests/init.pp
touch owncloud_users/manifests/config.pp
touch owncloud_users/files/create_oc_users.sh
touch owncloud_users/templates/user_list.csv.erb
```

Include module in apps node in site.pp file

![image](https://github.com/user-attachments/assets/c631e2d3-3ef4-46a6-88a0-6fbfa2508dd3)

### Module Functionality

init.pp
```
class owncloud_users {
  include owncloud_users::config
}
```

config.pp
```
class owncloud_users::config {

  file { '/opt/create_oc_users.sh':
    ensure  => file,
    mode    => '0755',
    owner   => 'root',
    group   => 'root',
    source  => 'puppet:///modules/owncloud_users/create_oc_users.sh',
  }

  file { '/opt/user_list.csv':
    ensure  => file,
    mode    => '0644',
    owner   => 'root',
    group   => 'root',
    content => template('owncloud_users/user_list.csv.erb'),
  }

  exec { 'create_owncloud_users':
    command     => '/opt/create_oc_users.sh /opt/user_list.csv',
    path        => ['/bin', '/usr/bin'],
    refreshonly => true,
    subscribe   => [ File['/opt/create_oc_users.sh'], File['/opt/user_list.csv'] ],
  }
}
```

user_list.csv.erb
```
# random passwords
<% (1..20).each do |i| -%>
ocuser<%= '%02d' % i %>,<%= "A#{rand(100..999)}b@#{rand(100..999)}Z" %>
<% end -%>

# nonrandom passwords
# <% (1..20).each do |i| -%>
# ocuser<%= "%02d" % i %>,P@ssw0rd!<%= "%02d" % i %>
# <% end -%>
```

create_oc_users.sh
```
#!/bin/bash

CSV_FILE="$1"
OCC_PATH="/var/www/owncloud/occ"
WEB_USER="www-data"

if [[ ! -f "$CSV_FILE" ]]; then
  echo "CSV file not found!"
  exit 1
fi

while IFS=, read -r username password; do
  echo "Creating OwnCloud user: $username"

  sudo -u "$WEB_USER" OC_PASS="$password" php "$OCC_PATH" user:add \
    --password-from-env \
    --display-name="$username" "$username"

  sudo -u "$WEB_USER" php "$OCC_PATH" user:force-password-reset "$username"

done < "$CSV_FILE"
```

Theoretically this will create the users with random passwords and generate users_list.csv which contains all user info. Next step is to test