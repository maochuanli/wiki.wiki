## CentOS6
> https://www.cyberciti.biz/faq/disable-linux-firewall-under-centos-rhel-fedora/
```bash
# service iptables save
# service iptables stop
# chkconfig iptables off
```



## CentOS7
> https://www.liquidweb.com/kb/how-to-stop-and-disable-firewalld-on-centos-7/
```bash
systemctl status firewalld
systemctl start firewalld
systemctl stop firewalld
systemctl disable firewalld
```
