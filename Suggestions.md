#Suggestions
**Use iTerm2 in OS**  
The terminal in OS doesn't support 256-color, so it's better to use [iTerm2](www.iterm2.com) instead.  
**Set utf-8 in PuTTY**  
The default coding in [PuTTY](http://www.chiark.greenend.org.uk/~sgtatham/putty/) doesn't support Unicode, so there may be some display errors when using vim in PuTTY. Correct it by setting PuTTY "window"->"translation"->"received data assumed to be in which character set:" to be utf-8.  
**Fast Start Up in a Telnet Session**  
When you telnet to a remote machine and fire Vim on that machine, sometimes it takes a lot of time for Vim to start. Instead if you use `vim -X`, it will start vim almost instantaneously. This is because "-X" options tells vim not to connect to the local X server, which can save a lot of startup time. Also `vim -X --noplugin` will not load any plugins in $VIMRUNTIME/plugin directory. This will again speed up the starting and is very useful especially when running vim from a Disk mounted over NFS.