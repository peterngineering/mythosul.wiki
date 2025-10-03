Download and write the image out to a SD card.

 _*if using dd;_

     dd=./sdcard.img of=/dev/YOURDEVNAME bs=4M status=progress

**FOR PETE SAKES Don't overwrite anything by accident, double/triple check your target.

_or use your favorite image writer, whatever that may be._

***



*The default password for root is:* **1234**

*You can login to ssh using:* **mythtv/mythtv**

***

*If you need Wifi, edit /etc/wpa_supplicant.conf, before you install the sdcard or after, your choice. For some users it will
be easier to wait till its installed on the device. Then edit it using editor: nano*

1. If using ethernet/dhcp it should start mythfrontend automatic where it will likely prompt you for input to, soon as you do, and before you enter input it will likely find your backend server and write out its UPnP name and IP to /root/.mythtv/config.xml. Then it will seg and exit you back to terminal due to a bug. 

   _a. Reboot now and it should start backup connected to your mythbackend server._

   _b. Configure your basic audio/video settings at **Setup>SetupWizard** , the default audio will be headphones, change to hdmi if needed.
         For video just leave it on 'OpenGL High Quality'_

   _c. Go to **Setup>Audio>Use Internal Audio Control>Mixer Device** and change the option to _**'software'**_, then save,exit_

   _d. Go to **Setup>Video>Playback>Current Playback Video Profile>OpenGL High Quality>Standard and OpenGL YV12>Max Cpus>** and change the option to _**'4'**_, save,exit_

   _e. This step should be optional on rpi4, it uses vc4 with v3d and the higher quality of display is noticeable as well. For rpi3 and especially rpi2 though,  go back in again to **Setup>Video>Playback>Current Playback Video Profile>OpenGL High Quality>Standard and OpenGL YV12>Deinterlacer Quality(Double Rate)** and change the option to _**'Low quality'**_, save,exit_


2. If using [WiFi](https://github.com/peterngineering/mythosul/wiki/Wifi), exit the frontend and edit your wifi settings in /etc/wpa_supplicant.conf

    _a. You can reboot then or restart the frontend from : sh /etc/init.d/S99mythfrontend start_

    _b. Once it kicks back to the shell you can reboot or restart the service_

    _b. Configure your audio/video settings and test_



See the [wiki/Playback-Profile-Configuratin](https://github.com/peterngineering/mythosul/wiki/MythTv-Playback-Profile-Configuration) for specific tuning of playback profile:

