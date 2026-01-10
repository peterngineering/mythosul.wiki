### _**"On First Boot/Connection at times mythfronted can exit back to console with segfault after it chooses the backend"**_
This is not happening as much in most recent builds. Auditd is left enabled for now to keep an eye on the concern.
***




### _**"Commercial Detection and/or Look up Metadata - Status: Queued for a long time and getting worse"**_
* When running mythtv setup un-selecting "Commercial Detection or Look up metadata" will NOT be added to the default template from the mythtv-setup process and those options if they fall behind can and will over populate the jobqueue on slower setups.
* In the snapshots I have been testing from upstream, these options are hard coded in the 'default template'.
To have disable those for new recordings, a easy way is to update your 'default template' in the web interface of the server backend:
<code>
http://mythtv-server_ip:6544/dashboard/recrules
</code>
Then choose 'default' as your template when scheduling new recordings, this rule will apply to new recordings then.


***
***


### Tinkerboard
*needs onboard wifi added at some point (The onboard wifi has been reported to be VERY slow, even so, I will include it at some point, till then use a usb type if you need wifi.)