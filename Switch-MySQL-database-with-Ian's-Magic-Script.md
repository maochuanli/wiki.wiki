# Mount the NFS Server =

```bash
nznfssqlrevs:/db on /usr/local/db type nfs4

$ sudo mount nznfssqlrevs:/db /usr/local/db
```
# Switch mysql/mariadb between versions
```bash
$ sudo /usr/local/db/dbswitch mysql
    Available versions for mysql are: 5.5.45 5.5.51 5.5.52 5.5.57 5.5.60 5.6.26 5.6.39 5.7.14 5.7.19 5.7.22 8.0.11
    usage: /usr/local/db/dbswitch [-d] [-v] mysql|mariadb version

$ sudo /usr/local/db/dbswitch mysql 5.5.45
```
