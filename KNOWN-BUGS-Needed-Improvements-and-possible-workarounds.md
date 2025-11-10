### _**"On First Boot/Connection exits mythtv frontend with segfault after it chooses the backend"**_
My setup triggers a situation where the frontend exits, sometimes clean, sometimes not, right after 
the first connection and it populates the config.xml. This means you have to reboot after it does that or
login and start /etc/init.d/S99mythfrontend
*I want to work this out instead of making a autorestart procedure.*

Sometimes it connects on first boot then you can search and or/input a ip/hostname or it just finds it with UPnP
and comes right backup. But this isn't typical, most often that first run it exits. I will build with dbus later and see if it makes a difference. A full debug enabled build is slated too, so then i should be able to get full error messages.

1. I tested using a pre-staged config.xml, no change.
2. Made sure mythconfigdir is set, no change. I think this applies to the $HOME var needing set first too.

Once the frontend writes out the config.xml ip/hostname and UPnP  you wont likely see this specific seg again on subsequent boots.


***




### _**"Look up Metadata - Status: Queued"**_
*This option should be honored from the mythtv-setup process but it appears to not apply to the 'default template' or system side.
To have it auto-deselected for new recordings, a easy way is to update your 'default template' in the web interface of the server backend:
<code>
http://mythtv-server_ip:6544/dashboard/recrules
</code>
Then choose 'default' as your template when scheduling new recordings, this rule will apply to new recordings then.


***
***


### Tinkerboard
*needs onboard wifi added at some point (The onboard wifi has been reported to be VERY slow, even so, I will include it at some point, till then use a usb type if you need wifi.)