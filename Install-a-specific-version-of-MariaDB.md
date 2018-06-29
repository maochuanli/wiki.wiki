# Create a new yum.repo file: 
```
[root@maoserver kiwi]# cat /etc/yum.repos.d/mariadb10.0.32.repo
[mariadb.10.0.32]
name = MariaDB.10.0.32
baseurl = http://archive.mariadb.org/mariadb-10.0.32/yum/centos7-amd64
gpgkey=https://yum.mariadb.org/RPM-GPG-KEY-MariaDB
gpgcheck=1
```

# Clean up Old Installation:
* https://stackoverflow.com/questions/33362904/completely-remove-mariadb-or-mysql-from-centos-7-or-rhel-7#33394008
* `yum remove mariadb mariadb-server`
* `rm -rf /var/lib/mysql`
* `rm /etc/my.cnf`


# Install new MariaDB
* https://www.unixmen.com/enable-disable-repositories-centos/
* `yum --enablerepo=mariadb.10.0.32 install mariadb mariadb-server`

# Start up MariaDB Service 
* https://www.2daygeek.com/start-stop-restart-enable-reload-mysql-mariadb-server-service-in-linux/#
```
# For Sysvinit Systems, with version less than 10.1.8#
# service mysql start
or
# /etc/init.d/mysql start

# For Systemd Systems later than 10.1.8 #
# systemctl start mariadb.service
or
# systemctl start mysql.service
or
# systemctl start mariadb
or
# systemctl start mysql
```