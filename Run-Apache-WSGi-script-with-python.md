* Change the host name with command `echo "guo.place" | sudo tee   /etc/hostname > /dev/null`
* Reboot the EC2 instance
* Install the required packages:
  `sudo apt install libapache2-mod-wsgi apache2 apache2-bin apache2-data apache2-utils python ssl-cert -y`
  `sudo a2enmod ssl`
* By now, the apache service is running at the default port 80
* Setup apache wsgi
  ```
  sudo mkdir /var/www/python
  sudo chown www-data:www-data /var/www/python
  ```
* Create wsgi configuration file /etc/apache2/conf-available/wsgi.conf with content:
```
WSGIScriptAlias /upload /var/www/python/upload.py

<Directory /var/www/python/>
Order allow,deny
Allow from all
</Directory>
```

* Create the /var/www/python/upload.py processor
* Create the index.html file: /var/www/html/index.html
* Enable the wsgi configuration with command: `sudo a2enconf wsgi`
* Restart apache service: `sudo systemctl restart apache2`

By this stage, accessing the http server with IP address should be working and the upload file will be saved in /tmp directory

