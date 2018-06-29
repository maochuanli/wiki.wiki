https://superuser.com/questions/611839/how-can-i-find-out-which-user-groups-my-domain-user-belongs-to

Open a command prompt.

Type: `net user <userName> /domain`

It will list both Local and Global groups that user belongs to.

If you want it to only list the groups, you can use Find to filter it:

`net user <userName> /domain | find "Group"`

This has worked in all (NT) version of Windows since at least NT 4.

On Vista/2008 and above, you can also use `WhoAmI /Groups` to get a verbose list of group memberships (including their UIDs, etc.) for the current user.