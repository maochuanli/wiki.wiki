# Create a upgrade.ini file under ESP installation directory: 
  * C:\Kiwiplan\EspServ

```
[PARAMETERS]
sqlscripts=C:\Kiwiplan\EspServ\UpgradeFiles\2_UpgradeScripts
dbserver=<db_server_name>
dbname=<db_name>
dbuser=<db_user>
dbpassword=<db_user_password>
auto=yes
```

# Upgrade from a non-default directory
```
C:\Kiwiplan\EspServ\Upgrade.exe applyscriptfolder
```