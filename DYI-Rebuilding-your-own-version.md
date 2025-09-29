Download/clone the repo.
Extract and enter the top level directory.
Prepare your host per the buildroot minimal requirements guidelines, see their manual for that.

To make changes to mythosul; mythtv options or add/remove software in general:
1. Run 'make raspberrypi2 menuconfig' or make raspberrypi3 menuconfig' 
2. Run 'make raspberrypi2' or 'make raspberrypi3"
3. afterwards a sdcard.img will appear(if all went well) in the output/images location

      *if using dd;

         dd=./sdcard.img of=/dev/YOURDEVNAME bs=4M status=progress

     or use your favorite image writer, whatever that may be.
4. If you like your resulting new customized version, save it by running 'make savedefconfig', this will replace
the default one in configs with yours.

You can build your own for previous versions as you see fit but you will have to do your own back porting. I started this project from the old stack building on version 28 and worked my way up to fixes35. Following upstream just below the dev release is the easiest to maintain in my experiences. This being said, if your a diehard for version's 33/34 cause your distro only has version Xyz in its repos, then you can easily make those versions with this kit work for yourself with little effort as only a couple 'gotchas' will get in your way.
DYI builds should support for all the mythtv options. eg. Rebuilds should support X/wayland with the right options chosen)
   

Only the GCC toolchains are known to work, this is a mythtv specific limitation as my trials have shown all other packages upstream seem to build fine with Musl/UCLIBc as well, but YMMV.

