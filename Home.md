*In PROGRESS prior to next image releases of build42:
## MAJOR REWORK ##
  - Conversion to systemd/network manager.
  - Cleanup, and complete re-base of buildroot
  - Upgrade to buildroot 202502.9(released upstream Dec 11, 2025)
  - Add rootfs-expand/growpart to easily resize the root partition to fill available space on sdcard/media.
       *If you have a larger SDCARD and would like to try mythbackend(server) consider using the space for a /var/lib/mythtv mount, if you 
           use XFS for it be sure to re-enable the xfs systemd unit "xfs_scrub_all.timer", see the script "post-build.sh" for services that
               are disabled by default.
  - Add binary for btop
  - Add python3 bindings
  - Upgrade to GCC14.x


***
[See the Wiki QuickStart](https://github.com/peterngineering/mythosul/wiki/Quick-Start)
***


Welcome to the mythosul wiki!

What is mythosul?

At this time, primarily a  32bit MythTV OS UltraLite Embedded Appliance.

Currently: 
* This is intended to be used like an appliance not as a full OS with a compiler and continuous packaging updates.
   When your toaster works, does it need firmware updates that often? Obviously this is more complex than toasters but a solid embedded appliance OS/Apps does not either!
   An desktop or server OS has it's uses as do appliance types, don't confuse them. 

*This is a very minimalist but low resource usage 'mythtv v35 & os',(no plugins yet), but expanding mythtv options with each new build* 

Many options have not been tested and are still improving with each new build test.

### The default build releases for #build42+ will have most known working mythtv options enabled now for all boards. 
*You can still un-select what you don't want and rebuild yourself as an option. 
* Systemd/NetworkManager is being added to build42 all boards.
* The rpi zero W has been added back to the lineup as it is still useful for a limited backend in ultra low power scenarios. 

### The default mode is Frontend only startup.
* Backend support is included and mariadb is included but comes disabled by default. 
* While the backend support is included, be warned that on the older hardware, if your using commercial detection which is enabled by default from upstream, your job queues could take a VERY LONG TIME to FINISH and that could interrupt playback.
* Basic perl will be included soon just to get the mythconverg perl automatic backup scripts working. 
* Mythplugins are in the works as well, but not near ready for release testing.
 

**These builds are for my amusement and testing/learning and no warranty is given or implied.** 
*You may ask for a feature or improvement but I may not be able to provide all and may refer you to build your own and test in order for me to implement it first, if its complex.*
*It's very likely a DYI/rebuilder will run into a trivial situation they want option X from mythtv and it doesn't work right because I didnt test that, let me know which those you find and I will include/patch those fixes into this with little fuss.*

