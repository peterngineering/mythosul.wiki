## Rough estimate build times required for a full rebuild(NOT USING CCACHE), anywhere from 45min to 90min.

     My Apple M1(UTM Debian12 aarch64 8GBRam/8VCPUs) can build it from scratch,
     with Download cache in about an hour, and using very little power.


## Prepare your host per the buildroot minimal requirements guidelines, see their manual for that.
    I advise you rebuild in a clean VM with only whats needed per the recommendations.
    To match any current setup closely and any hardcoded workarounds I may have included, 
    build under the first userid(1000) you create on that host!

***
***
## Download/clone this repo. Extract and enter the top level directory.


### To make changes to mythosul; mythtv options or add/remove software in general:

1. Run 'make raspberrypi2 menuconfig' or make raspberrypi3 menuconfig'

2. Run 'make raspberrypi2' or 'make raspberrypi3'

3. A 'sdcard.img' file will appear(if all went well) in the output/images location
***
***
**FOR PETE SAKES** Don't overwrite anything by accident, double/triple check your target.
***
***
     _*if using dd;_

         _dd=./sdcard.img of=/dev/YOURDEVNAME bs=4M status=progress_

    _or use your favorite image writer, whatever that may be._

4. If you like your resulting new customized version, save it by running 'make savedefconfig', this will replace the
one shipped with mythosul



***
***

You can build your own for previous mythtv versions as you see fit but you will have to do your own back porting, if needed.

I started this project from the old stack building on version 28 and worked my way up to fixes35. 

Following upstream just below the dev release is the easiest to maintain in my experiences. 

This being said, if your a diehard for version's 33/34 cause your distro only has version Xyz in its repos, then you can easily make those versions with this kit work for yourself with little effort as only a couple 'gotchas' will get in your way.

DYI builds should support for all the mythtv options. eg. Rebuilds should support X/wayland(with the right options chosen)
       Be warned: I have not tested a x11/wayland build. You gonna be exploring.

Only the GCC toolchains are known to work, this is a mythtv specific limitation as my trials have shown all other packages upstream seem to build fine with Musl/ucLIBc as well, I had a little success with other toolchains but it gets deep fast, but YMMV.


***
Systemd:
I have tested using this and it works but adds some complexity/overhead I don't want included at this time.

***
NetworkManager:
For now, It's not that hard to edit one file to use wifi. If you wifi hoping, pretty sure you can just add more entries
for hotspots with mythservers as you need them.

***
My opinion for lean/lite/minimal preferred is that this project is embedded an appliance like, not a full distro. While you can make it a fuller distro at your own option, it will still be based in embedded roots tech. 
Don't get me wrong, I like Systemd and NetworkManager but at some point with embedded, consider with low resources, the analogy:
 they are like convenience store shopping with pennies.

 