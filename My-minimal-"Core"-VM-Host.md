OK I've been thinking of this project for way too long. Time to finally get the thoughts on "paper".


My idea and desire:
To have a minimal bare metal Linux core that I can run on a laptop with a full graphical environment where I can run virtual machines from.

I have been very impressed with Tiny Core Linux (and the now dead Damn Small Linux).  TCL only takes 11 MB of diskspace and has a graphical "desktop"  this is the ultimate goal, but the problems I've found are difficult to find 64 bit support

- "vmlinuz64 allows you to use all of your RAM but the apps can only access 4Gbytes". http://forum.tinycorelinux.net/index.php?topic=14984.0

Use less than 700 MB of disk space (with xorg or equivalent installed)
Have Wifi support (possibly even some sort of virtual wifi support) - where the guest VM will be able to control the wifi
 - you can change wifi network from a guest VM


Webpage to start and stop VM's (so I could log into the webpage from a guest to control the host)
 - Reconfigure the guests (change the RAM and CPU) quickly
 - start and stop VM's from the webpage (ala vCenter or ProxMox)
 - Start and Stop containers (Portainer or similar)


It can run a basic "desktop" environment as a fallback:
 - run in browser only mode (use less than 600 MB RAM, while running a youtube video)
 - be able to VNC or Remote Desktop into other systems
 - run a very light window manager (AwesomeWM)
 - be a webserver and firewall

 - Boot headless or into graphical light DM type of interface







