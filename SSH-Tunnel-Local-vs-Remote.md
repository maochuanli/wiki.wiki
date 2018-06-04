> https://unix.stackexchange.com/questions/115897/whats-ssh-port-forwarding-and-whats-the-difference-between-ssh-local-and-remot 

 * Run the tunnel in background: -f -N is what you are looking for
```bash
ssh -f -N -L MY_LOCAL_PORT:FOREIGN_ADDRESS:FOREIGN_PORT MYUSER@SSH_SERVER
```
 * ![](https://i.stack.imgur.com/a28N8.png)
 * ![](https://i.stack.imgur.com/4iK3b.png)