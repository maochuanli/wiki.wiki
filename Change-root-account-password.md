> https://www.cyberciti.biz/faq/mysql-change-root-password/

```bash
$ mysqladmin -u root password NEWPASSWORD

$ mysqladmin -u root -p'oldpassword' password newpass
```

```mysql
mysql> use mysql;
mysql> update user set password=PASSWORD("NEWPASSWORD") where User='nixcraft';
mysql> flush privileges;
mysql> quit
```