### Secure Owncloud over HTTPS
#### install certbot letsencrypt
```
sudo apt update

sudo apt install certbot python3-certbot-apache -y
```

#### Enable Apache SSL & Rewrite Modules
```
sudo a2enmod ssl

sudo a2enmod rewrite

sudo systemctl restart apache2
```

#### Run Certbot to Get the SSL Certificate

`sudo certbot --apache -d group-b.op-bit.nz`

Here I got:

This site can’t provide a secure connection
group-b.op-bit.nz sent an invalid response.
Try running Windows Network Diagnostics.
ERR_SSL_PROTOCOL_ERROR

When trying to get to the site with https

So i ran the following `sudo certbot --apache -d group-b.op-bit.nz` and gave them my email

I can now access owncloud securely over https

![image](https://github.com/user-attachments/assets/085949b6-c33f-4667-a92b-556824409b7f)

### Security Considerations
#### Enable HSTS header in Apache config

Add following line to /etc/apache2/sites-available/owncloud-le-ssl.conf <VirtualHost *:443> block for HSTS

`Header always set Strict-Transport-Security "max-age=31536000; includeSubDomains; preload"`

#### Disable TLS 1.0/1.1

Adjust /etc/apache2/mods-available/ssl.conf

![image](https://github.com/user-attachments/assets/dcc128db-add6-4847-962e-87b0e04476d2)

This disables old, insecure SSL/TLS versions (SSLv2, SSLv3, TLS 1.0, 1.1), allows only strong encryption ciphers, and forces the server to choose the safest cipher order to ensure secure HTTPS connections.

#### Test with: openssl s_client -connect group-b.op-bit.nz:443

![image](https://github.com/user-attachments/assets/97cf15a1-6c3d-44e8-836f-246863655a5e)

### Testing certificate renwal process

![image](https://github.com/user-attachments/assets/a7b85237-7661-4bdb-a964-a89559e978fe)

![image](https://github.com/user-attachments/assets/a60950a4-13a7-42cb-8b5c-e8998472e0ba)

Add last line to file to tell certbot to reload apache2 when the domain is renwed

### Browser Compatibility testing

Previous testing done in chrome

Links pasted and then https replaced with http

Edge: 
![image](https://github.com/user-attachments/assets/9b970b96-4ffe-49c7-9f8d-ffb27650b8cf)

Firefox:
![image](https://github.com/user-attachments/assets/7064a08f-2682-47ac-b398-3b94b3baeafe)
