> https://superuser.com/questions/37738/how-to-reliably-keep-an-ssh-tunnel-open

# autossh

Sounds like you need autossh. This will monitor an ssh tunnel and restart it as needed. We've used it for a couple of years and it seems to work well.
```bash
autossh -M 20000 -f -N your_public_server -R 1234:localhost:22 -C

autossh -M 20000 -f -N cubie@a.b.c.d -R 2222:localhost:22 -C

autossh -M 20000 -f -N -i ~/.ssh/id_rsa -C  -p 8443 cubie@guo.place -R 2222:localhost:22
```
Only '-f' parameter is for autossh, all others are for ssh command
With '-f' parameter for autossh, password login is not supported. 

-f, leave autossh in background

-N - for ssh, no command execution
-C - for compression of data