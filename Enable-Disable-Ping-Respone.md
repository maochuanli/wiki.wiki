> https://www.thegeekstuff.com/2010/07/how-to-disable-ping-replies-in-linux/

## Enable
```bash
# echo "1" >  /proc/sys/net/ipv4/icmp_echo_ignore_all
# sysctl -w net.ipv4.icmp_echo_ignore_all=0
```

## Disable
```bash
# echo "0" >  /proc/sys/net/ipv4/icmp_echo_ignore_all
# sysctl -w net.ipv4.icmp_echo_ignore_all=0
```
## Permanent Change
```bash
# emacs /etc/sysctl.conf with

    net.ipv4.icmp_echo_ignore_all = 1

# sudo sysctl -p
```