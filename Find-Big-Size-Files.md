# Syntax for RedHat  CentOS  Fedora Linux

```bash
find {/path/to/directory/} -type f -size +{size-in-kb}k -exec ls -lh {} \; | awk '{ print $9 ": " $5 }'

find /var/log -type f -size +100000k -exec ls -lh {} \; | awk '{ print $9 ": " $5 }'
```

# Syntax for Debian  Ubuntu Linux =

```bash
find {/path/to/directory} -type f -size +{file-size-in-kb}k -exec ls -lh {} \; | awk '{ print $8 ": " $5 }'

find . -type f -size +10000k -exec ls -lh {} \; | awk '{ print $8 ": " $5 }'
```
