# Notes

 * map.activation.code.list.txt file need be copied over to /kiwi/installers directory, as nzrefresh-it server is not available
 * MAP database needs upgrade if ESP failed to connects to MAP or MES failed to start up MapIntegration Service
 * Run startup.bat script on windows machine with Administrator privilege as it needs that! 
 * Add root_password = Mapadm99! entry to the kiwi.ini file on linux box
 * Updaet SYS/JM with: 
```
        sys.jm.keep.as.is = True
        sys.jm.on = BOARDS,COLOUR,FEEDBCK,JBSPEC,JOBS,LABELDAT,MACHINES,ORDERS,PAPERS,PCSSCH,ROUTING,SHFTDWN,TOOLING,WASTE
```
 * **Remember to delete the extra KIWIOPTIONS elements**