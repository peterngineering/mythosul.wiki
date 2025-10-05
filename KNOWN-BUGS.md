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
*This option should be honored from the mythtv-setup process but it appears to not always apply.*

showing up in logs and web status, even though you may have not choose or you may have un-selected that option.  This may be something that is hardcoded into mythtv as a preset for the database templating. TBD


I will include a couple scripts soon in:

         /home/mythtv/bin

that can be used to toggle the settings for this in the database.
*ofc a backup of mythconverg will need to be made prior to using.


***
***


### Tinkerboard has no sound,but audio devices present. Comparing to Debian builds.
*It seems the debian/armbian versions are using a newer kernel and the current I setup going here is missing 
the 'snd_soc_hdmi_codec' module. Researching more on it.