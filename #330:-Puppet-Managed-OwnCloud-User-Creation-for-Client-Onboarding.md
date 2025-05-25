### Add occ command to path for script accessibility

Impossible as it is php script not an executable, instead make an alias and then make alias persistent:
```
echo "alias occ='sudo -u www-data php /var/www/owncloud/occ'" >> ~/.zshrc

source ~/.zshrc
```

Now a command like `occ user:list` works. This is important for my personal session testing, it is not required for the scripts to work as they use the full path from variables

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

echo "🔧 Enabling password_policy app (if not already enabled)..."
sudo -u "$WEB_USER" php "$OCC_PATH" app:enable password_policy

echo "🛠️  Setting global password expiration to 90 days..."
sudo -u "$WEB_USER" php "$OCC_PATH" config:app:set password_policy password_lifetime --value=90

echo "👤 Creating OwnCloud users from CSV..."
while IFS=, read -r username password; do
  echo "➡️  Creating user: $username"

  sudo -u "$WEB_USER" OC_PASS="$password" php "$OCC_PATH" user:add \
    --password-from-env \
    --display-name="$username" "$username"

  echo "⏳ Expiring password for $username (forces reset on first login)..."
  sudo -u "$WEB_USER" php "$OCC_PATH" user:expire-password "$username" 0

done < "$CSV_FILE"

echo "✅ All users created and password reset enforced."
```

Set Force Password reset to yes as it wasn't applying through my scripts? Known issue https://github.com/owncloud/password_policy/issues/66

![image](https://github.com/user-attachments/assets/10cefb9e-0ca7-46a1-8878-2481e1a005d4)

### Testing

![image](https://github.com/user-attachments/assets/8dc92e63-f565-4dee-a909-2717d438dc38)

After logging in as ocuser20 we get this page:

![image](https://github.com/user-attachments/assets/952c098d-f458-410a-8334-17d3f3bdd88b)

Then after changing we get the expected dashboard:

![image](https://github.com/user-attachments/assets/d0abd9b6-189f-4961-822c-4aedc423965d)

Password lifetime set to 90 days as per script:

![image](https://github.com/user-attachments/assets/168cc8d2-23cd-4e3d-8192-3d31194728fa)

