Download and write the image out to a SD card.

 _*if using dd;_

     dd=./DEVICEIMAGENAME.img of=/dev/YOURDEVTARGETNAME bs=4M status=progress

**FOR PETE SAKES Don't overwrite anything by accident, double/triple check your target.

_or use your favorite image writer, whatever that may be._

***



* The default password for root is:* **1234**

* You can login to ssh using:* **mythtv/mythtv**

**RECOMMEND CHANGING BOTH OF THESE during/at your first install.


***

* If you be using wifi on your install or as the default , without eth0 connected.
* Use the default NetworkManager tools:
    * nmtui-connect
    * nmtui-edit
    * nmcli


### mythfrontend will NOT start from it's systemd unit by default until a valid connection is active.
 - eg. ETH0 or WLAN0 needs to be operational.
 - The mythfrontend systemd unit will keep checking trying indefinitely to restart.
   -This is by design so that if your not using eth0, you can enable your wifi using 'nmtui-connect'. 
 - If you are using eth0 and have a valid link, it should automatically start mythfrontend. 

Having mythfrontend autostart without checking that one of the two network devices are up and operational leads to the frontend getting in the way. 

* Once you have a valid network connection,  mythfrontend should startup and find your mythbackend server by UPnP or avahi, if not select 'Search' to nudge it or worst case enter in your backend server manually.

   _a Configure your basic audio/video settings at **Setup>SetupWizard** , the default audio will be headphones, change to hdmi if needed.
         For video just leave it on 'OpenGL High Quality'_

   _b. Go to **Setup>Audio>Use Internal Audio Control>Mixer Device** and change the option to _**'software'**_, then save,exit_

   _c. Go to **Setup>Video>Playback>Current Playback Video Profile>OpenGL High Quality>Standard and OpenGL YV12>Max Cpus>** and change the option to _**'4'**_, save,exit_

   _d. Finally, go back in again to **Setup>Video>Playback>Current Playback Video Profile>OpenGL High Quality>Standard and OpenGL YV12>Deinterlacer Quality(Double Rate)** and change the option to _**'Low quality'**_, save, exit_ 


See the [wiki/Playback-Profile-Configuratin](https://github.com/peterngineering/mythosul/wiki/MythTv-Playback-Profile-Configuration) for specific tuning of playback profile:

