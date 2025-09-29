Welcome to the mythosul wiki!

What is mythosul?

MythTV OS UltraLite

Currently: 
*This is bare bones mythtv v35* 

Many options have not been tested and are still improving with each new build test.

You can build your own for previous versions as you see fit but you will have to do your own back
porting. I started this project from the old stack building on version 28 and worked my way up to fixes35. Following upstream just below 
the dev release is the easiest to maintain in my experiences. This being said, if your a diehard for version's 33/34 cause your distro only has
version Xyz in its repos, then you can easily make those versions with this kit work for yourself with little effort as only a couple 'gotchas' will get in your way.

You can run minimal frontend only or dyi builds with support for all the mythtv options.
Backend support is included and mariadb is included but comes un-enabled by default. While the backend support is included, be
warned that on the older hardware, your job queues could take a VERY LONG TIME to FINISH and that can interrupt playback if using
a all-in-one setup. For a backend, except for extreme low power uses, I recommend you use a rpi4/5 which has better
device support for storage and it they will do job queues in a respectable timely manner. 

**The default mode is Frontend only startup.**

(mythplugins are in the works, but getting perl working has been as they say in the UK, "A bugger!")

*drm/mesa3d dri have only been tested so far, but I have an original tinkerboard with a Cortex-a17 I might test.*

Also note:
currently, no X11 releases(but dyi rebuilds will support X/wayland with the right options chosen),
**currently working only on 32bit versions and only hardware that is capable of 32bit**
 *some of the following are 64bit/32bit chips* but the userland thus far will only be in 32bit.
    

 
DIY'er's/rebuilders Note:  Only the GCC toolchains are known to work, this is a mythtv specific limitation as my trials have shown all other packages upstream seem to build fine with Musl/UCLIBc as well, but YMMV.

These builds are for my amusement and testing/learning and no warranty is given or implied. 
You may ask for a feature or improvement but I may not be able to provide all and may refer you to build your own and test in order for me to implement it first, if its complex.
It's very likely a DYI/rebuilder will run into a trivial situation they want option X from mythtv and it doesn't work right because I didnt test that, let me know which those you find and I will include/patch those fixes into this with little fuss.



