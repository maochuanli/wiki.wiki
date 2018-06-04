> https://stackoverflow.com/questions/8328250/centos-64-bit-bad-elf-interpreter

# To install (baseline) support for 32-bit executables

> Most desktop Linux systems in the Fedora/Red Hat family:

## pkcon install glibc.i686
Possibly some desktop Debian/Ubuntu systems?:
```bash
pkcon install ia32-libs
```

## Fedora or newer Red Hat, CentOS

```bash
sudo dnf install glibc.i686
```

## Older RHEL, CentOS

```bash
sudo yum install glibc.i686
```
## Even older RHEL, CentOS
```bash
sudo yum install glibc.i386
```

## Debian or Ubuntu
```bash
sudo apt-get install ia32-libs
```
