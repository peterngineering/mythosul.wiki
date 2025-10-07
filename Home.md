Welcome to the mythosul wiki!

What is mythosul?

MythTV OS UltraLite

Currently: 
*This is bare bones mythtv v35, expanding with each new build* 

Many options have not been tested and are still improving with each new build test.

### The default build releases for #build41+ will have most known working mythtv options enabled now for all boards (except the rpi2). 
*You can still unselect what you don't want and rebuild yourself as an option. Systemd is being tested and will be included in the future
 for most boards as well, except the rpi2 will be held back for a bit.*
 
### The default mode is Frontend only startup.
*Backend support is included and mariadb is included but comes un-enabled by default. While the backend support is included, be
warned that on the older hardware, your job queues could take a VERY LONG TIME to FINISH and that can interrupt playback if using
a all-in-one setup. For a backend, except for extreme low power uses, I recommend you use a rpi4/5 or tinkerboard which has better
device support for storage and they will do job queues in a respectable timely manner.* 

**(mythplugins are in the works, but getting perl deps working(in the right order) has been, as they say in the UK, "A bugger!")**


**These builds are for my amusement and testing/learning and no warranty is given or implied.** 
*You may ask for a feature or improvement but I may not be able to provide all and may refer you to build your own and test in order for me to implement it first, if its complex.*
*It's very likely a DYI/rebuilder will run into a trivial situation they want option X from mythtv and it doesn't work right because I didnt test that, let me know which those you find and I will include/patch those fixes into this with little fuss.*



