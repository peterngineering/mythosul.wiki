## Rough estimate build times required for a full rebuild(NOT USING CCACHE), anywhere from 45min to 120+min. 
Depending on the hardware being used.

     My Apple M1(UTM Debian12 aarch64 8GBRam/8VCPUs) can build it from scratch,
     with Download cache in about 1-2 hrs, and using very little power. It is quite a bit faster to build for me
     on my apple m1 than it is for my old x86_64 laptop with ryzen5 6-core. Both are from around 2020/2021.


## Prepare your host per the buildroot minimal requirements guidelines, see their manual for that.
    I advise you rebuild in a clean VM with only whats needed per the recommendations.
    To match any current setup closely and any hardcoded workarounds I may have included, 
    build under the first userid(1000) you create on that host!

***
***
## Download/clone this repo. Extract and enter the top level directory.


### To make changes to mythosul; mythtv options or add/remove software in general:
*substitute X for version 0/2/3/4 etc. Raspberrypi example given.

1. Run 'make raspberrypiX_defconfig'

2. Run 'make raspberrypiX menuconfig' #make your changes

3. Run 'make raspberrypiX' 

4. A 'sdcard.img' file will appear(if all went well) in the output/images location

5. If you like your resulting new customized version, save it by running 'make savedefconfig', this will replace the
one shipped with mythosul



***
***

You can build your own for previous mythtv versions as you see fit but you will have to do your own back porting, if needed.
I started this project from the old stack building on version 28 and worked my way up to fixes35. 

DYI builds should support for all the mythtv options. eg. Rebuilds should support X/wayland(with the right options chosen)
       Be warned: I have not tested a x11/wayland build. You gonna be exploring.

Only the GCC toolchains are known to work, this is a mythtv specific limitation as my trials have shown all other packages upstream seem to build fine with Musl/ucLIBc as well, I had a little success with other toolchains but it gets deep fast, but YMMV.





 