## Show current Repository Status
 * http://svnbook.red-bean.com/en/1.7/svn.ref.svn.c.status.html

```bash
svn status -u upg bin/upgcmd | grep "*"
    '*' A newer revision of the item exists on the server.
--show-updates (-u) 
--verbose (-v)
```

## Check out a SVN repository With latest changes or a Specific Revision Number ==
 * http://svnbook.red-bean.com/en/1.5/svn.ref.svn.c.checkout.html
```bash
svn co svn+ssh://corona2/svn/map/dev_branches/9.10_dev
svn checkout URL[@REV]... [PATH]
svn checkout url://repository/path@1234 WORK_DIR_1234R
--revision (-r) REV
```

## Update SVN Work Directory with Latest Code change or a Specific Revision Number
 * http://svnbook.red-bean.com/en/1.7/svn.ref.svn.c.update.html

```bash
svn update [--revision (-r) REV]
```

## Show 2 Revisions Difference
 * http://svnbook.red-bean.com/en/1.7/svn.ref.svn.c.diff.html

```bash
diff [-c M | -r N[:M]] [TARGET[@REV]...]

-c M is Equivalent as: -r M-1:M

diff [-r N[:M]] --old=OLD-TGT[@OLDREV] [--new=NEW-TGT[@NEWREV]] [PATH...]

diff OLD-URL[@OLDREV] NEW-URL[@NEWREV]

```

## Show Log history of a range of Revisions, a specific Revision or All Revisions
 * http://svnbook.red-bean.com/en/1.7/svn.ref.svn.c.log.html

```bash
svn log [PATH]

svn log URL[@REV] [PATH...]

$ svn log --revision 5:19    # shows logs 5 through 19 in chronological order
$ svn log -r 19:5            # shows logs 5 through 19 in reverse order
$ svn log -r 8               # shows log for revision 8
$ svn log foo.c
$ svn log http://foo.com/svn/trunk/code/foo.c

svn log -v -r 45036 bin/upgcmd
svn log -v -r HEAD:BASE bin/upgcmd
```
