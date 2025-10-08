### Probably need to add TZDATA to use this as a backend, haven't tried it yet, but will add it as needed.

***

### Prepare for transition to NetworkManager and Systemd on all boards except rpi2.

***



### Include autologin of root and and/or workaround for the default first connect to mythserver bug:
where frontend exits back to shell after it writes to the config.xml, subsequent connects after it populates config.xml are normal.

* Check upstream for possible fixes.

*This happens when: using bonjour or not,  running as root/user or using systemd or not.*


***

### Fix/remove any hardcoded workarounds, such as chown user 1000:1000 in mythtv.mk or *.sh scripts
*Currently when rebuilding it expects build user to have uid=1000

***

### Add branch with debug enabled
rename those configs to:  name_debug_defconfig

***

### Finish up mythplugins dependencies work
*perl, then python

***

### Add pre-defined /var/lib/mythtv/$STORAGEGROUP shares to a samba config so that when using server, it will share out the storage groups to the frontends with minimal effort
  *samba preferred over NFS so that OtherOS's will have easy access

***

### periodically but not that often: retest and/then release a fully loaded build with all mythtv options built in 
  *minimal frontend with plugin support will be the base target, others can rebuild as needed or convince me my why I should include option X in the default

***


### add a logcleanup

***

### Longer Term:
Configure and build for rpi5
" " " asus/tinkerboard version

***

### Further out
Test and build x86_64/QEMU generic

***