Welcome to the mythosul wiki!

What is mythosul?

MythTV OS UltraLite

Currently: 
*This is bare bones mythtv v35* 

Many options have not been tested and are still improving with each new build test.
** I alternate the releases between minimal frontend lite builds to full builds(with whatever is working included)**



**The default mode is Frontend only startup.**


Backend support is included and mariadb is included but comes un-enabled by default. While the backend support is included, be
warned that on the older hardware, your job queues could take a VERY LONG TIME to FINISH and that can interrupt playback if using
a all-in-one setup. For a backend, except for extreme low power uses, I recommend you use a rpi4/5 which has better
device support for storage and it they will do job queues in a respectable timely manner. 

(mythplugins are in the works, but getting perl working has been, as they say in the UK, "A bugger!")


**These builds are for my amusement and testing/learning and no warranty is given or implied.** 
*You may ask for a feature or improvement but I may not be able to provide all and may refer you to build your own and test in order for me to implement it first, if its complex.*
*It's very likely a DYI/rebuilder will run into a trivial situation they want option X from mythtv and it doesn't work right because I didnt test that, let me know which those you find and I will include/patch those fixes into this with little fuss.*



