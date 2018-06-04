# Change the Linux Time Zone
```bash
sudo dpkg-reconfigure tzdata
```


# Change the Locale
```bash
vi ~/.profile
    export LC_ALL=en_US.UTF-8

sudo dpkg-reconfigure locales
    choose the en_US.UTF-8 locale(s) to install
```
