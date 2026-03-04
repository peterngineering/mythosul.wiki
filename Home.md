## build 42 MAJOR REWORK ##
  - Conversion of to systemd/network manager
  - release lineup changes
    * Only 'pc-x86_64_efi generic/rpi0w/rpi2/rpi3/rpi4' currently being built and released(plus rpi5 later)
      * 32bit will be maintained up to rpi3 compatible models, 4 and above will be 64bit with vulkan enabled.
   - more testing of usage as backend done with some tweaks.
  - rpi4, convert from 32bit to 64bit, add vulkan.
  - remove tinkerboard from release lineup.
  - Cleanup, and complete re-base of buildroot
  - Upgraded to buildroot 202502.9(released upstream Dec 11, 2025)
  - Added rootfs-expand/growpart to easily resize the root partition to fill available space on sdcard/media.
  - Added binary only package for btop
  - Added basic perl support for mythdb backups perl scripts to work
  - Upgraded toolchain: binutils, GCC14.x
  - Added generic pc_x86_64-efi-defconfig, (creates disk image that can run from usb and optionally be installed with dd) 
          * This configuration will have a larger software feature set than what is on the SBC's 
          * only tested on a few older machines. I can add more drivers on request. 
          * Have not tested my x86_64 image in qemu/kvm yet, but some kernel support is enabled for it.


TODO for build43:
*** For the next release build43(late spring/summer)
  - testing addition of python3 support to images
  - Continue adding more perl packages to make progress in preparation for mythplugin inclusion. 


***
***
      

***
[See the Wiki QuickStart](https://github.com/peterngineering/mythosul/wiki/Quick-Start)
***


Welcome to the mythosul wiki!

What is mythosul?

MythTV OS UltraLite Embedded Appliance for raspberrypi 0/2/3/4 and pc_x86_64_efi generic

Currently: 
* This is intended to be used like an appliance not as a full OS with a compiler and continuous packaging updates.
* This is a very minimalist but low resource usage 'mythtv v35 & os',(no plugins yet), but expanding mythtv options with each new build* 
* Many options have not been tested and are still improving with each new build test.

### The default build releases for #build42 has most commonly used known working mythtv configuration options enabled now for all boards. 
*You can still un-select what you don't want and rebuild yourself as an option. 
* Systemd/NetworkManager was added in build42
* The rpi zero W has been added back to the lineup as it is still useful for a limited backend in ultra low power scenarios. Don't expect 
  video playback to work smoothly directly on the rpi0*. While SD playback did work with Omx when that was included upto mythtv 31ish, that is no longer the case with v3d/mesa/drm. I'm not sure exactly why not, other than the fact the proprietary hardware method with omx was more efficient on the arm6.  Technically one could build a omx enabled version but you would need to : a) Downgrade to mythtv 29-30ish or b) re-include the omx drivers back into the mythtv code. I'm not willing to invest in that myself because the rpi0 with the arm6 is really the only loss in the conversion from omx to v3d/mesa/drm. It was very a very underpowered cpu anyway and a arm cortex-a7 such as the rpi2 is superior to it for this project and a suitable low power replacement.

### The default mode is Frontend only startup.
* Backend support is included and mariadb is included but comes disabled by default. 
* While the backend support is included, be warned that on the older hardware, if your using commercial detection which is enabled by default from upstream, your job queues could take a VERY LONG TIME to FINISH and that could interrupt playback.
* Basic perl will be included soon just to get the mythconverg perl automatic backup scripts working. 
* Mythplugins are in the works as well, but not near ready for release testing.
 

**These builds are for my amusement and testing/learning and no warranty is given or implied.** 
*You may ask for a feature or improvement but I may not be able to provide all and may refer you to build your own and test in order for me to implement it first, if its complex.*
*It's very likely a DYI/rebuilder will run into a trivial situation they want option X from mythtv and it doesn't work right because I didnt test that, let me know which those you find and I will include/patch those fixes into this with little fuss.*

