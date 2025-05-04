### PHP Installation

![image](https://github.com/user-attachments/assets/cf763868-d82a-4865-bded-079940e0355e)

Owncloud user password is the same as the db-b server password

Add PHP repo and update it:

```
sudo add-apt-repository ppa:ondrej/php
sudo apt-get update
```

Install PHP 7.4 and required extensions:

```
sudo apt install php7.4 libapache2-mod-php7.4 php7.4-common \
php7.4-mbstring php7.4-xmlrpc php7.4-soap php7.4-apcu \
php7.4-smbclient php7.4-ldap php7.4-redis php7.4-gd \
php7.4-xml php7.4-intl php7.4-json php7.4-imagick \
php7.4-zip php7.4-mysql php7.4-curl php7.4-bz2 php7.4-gmp
```

Configure php memory limit `sudo sed -i 's/memory_limit = .*/memory_limit = 512M/' /etc/php/7.4/apache2/php.ini
`

Verify version with `php -v`

### Apache Web Server Config

Verify installation `apachectl -v`

Firewall Config:

```
sudo ufw enable
sudo ufw allow "Apache Full"
sudo ufw status
```

![image](https://github.com/user-attachments/assets/088b93cf-0279-49f0-9d15-5acb5239dfa3)

Install modules: `sudo a2enmod dir env headers rewrite`

Restart service `sudo systemctl restart apache2`

![image](https://github.com/user-attachments/assets/967f93ac-a7b6-4111-a75d-1d9d83b642e0)


### ownCloud Installation

Add repo:

`echo 'deb http://download.opensuse.org/repositories/isv:/ownCloud:/server:/10/Ubuntu_22.04/ /' | sudo tee /etc/apt/sources.list.d/isv:ownCloud:server:10.list`

Add repo key:

`curl -fsSL https://download.opensuse.org/repositories/isv:ownCloud:server:10/Ubuntu_22.04/Release.key | \
gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/isv_ownCloud_server_10.gpg > /dev/null`

The update and install ownCloud:

```
sudo apt update
sudo apt install owncloud-complete-files
```

### Apache Config for ownCloud

Create and edit /etc/apache2/sites-available/owncloud.conf

```
<VirtualHost *:80>
	ServerName group-b.op-bit.nz
	DocumentRoot /var/www/owncloud

	<Directory /var/www/owncloud>
		Options -Indexes +FollowSymLinks
		AllowOverride All
		Require all granted
		DirectoryIndex index.php
		FallbackResource /index.php

		<IfModule mod_dav.c>
			Dav off
		</IfModule>

		SetEnv HOME /var/www/owncloud
		SetEnv HTTP_HOME /var/www/owncloud
	</Directory>

	ErrorLog ${APACHE_LOG_DIR}/error.log
	CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
```

Install apache modules `sudo a2enmod ssl headers env rewrite dir mime setenvif`

Enable site and restart apache

```
# Disable default site
sudo a2dissite 000-default.conf
# Enable owncloud config
sudo a2ensite owncloud.conf
# Restart Apache
sudo systemctl restart apache2
```

Set permissions:

```
sudo chown -R www-data:www-data /var/www/owncloud/
sudo find /var/www/owncloud/ -type d -exec chmod 755 {} \;
sudo find /var/www/owncloud/ -type f -exec chmod 640 {} \;
```

#### ownCloud available at: http://group-b.op-bit.nz/owncloud

username: admin     password: apps-b user password

Configure trusted domains `sudo -u www-data php /var/www/owncloud/occ config:system:set trusted_domains 1 --\
value=group-b.op-bit.nz`