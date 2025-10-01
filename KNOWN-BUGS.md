### _***"IMPORTANT DEPENDENCY UPDATES WITH CONFIGURATION USAGE:
 My custom naming usage in Config.in/mythtv.mk was not working as I expected, so I will rebuilding with a test change with configure options enabled and then disabled, then I will be then updating all the dependencies selections for those that need external support libraries. This could have been due to my custom naming or to the way br pulls in dependencies, either way, I want to see the external names for libraries and packages in the configs/* as they are in buildroot. So a rebase of that is at the front of the line now, to make sure the configure selections are working as intended."***_

***

### _**"First Boot/Connection exits mythtv frontend with segfault after it chooses the backend"**_
My setup triggers a situation where the frontend exits, sometimes clean, sometimes not, right after 
the first connection and it populates the config.xml

1. I tested using a prestaged config.xml, no change.
2. Made sure mythconfigdir is set, no change. I think this applies to the $HOME var needing set first too.

Once the frontend writes out the config.xml ip/hostname and UPnP  you wont likely see this specific seg again on subsequent boots.







### _**"Look up Metadata - Status: Queued"**_
*This option should be honored from the mythtv-setup process but it appears to not always apply.*

showing up in logs and web status, even though you may have not choose or you may have un-selected that option.  This may be something that is hardcoded into mythtv as a preset for the database templating. TBD


I will include a couple scripts soon in:

         /home/mythtv/bin

that can be used to toggle the settings for this in the database.
*ofc a backup of mythconverg will need to be made prior to using.