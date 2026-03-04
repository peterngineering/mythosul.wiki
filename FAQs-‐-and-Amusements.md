***

Q. Why not build 64bit releases for the rpi3/4/5?

 - A. Those are 32/64bit capable units. I'm considering moving to 64bit only builds for the rpi4 and higher.

Q. You have included only mythtv-35 fixes using a snapshot from a commit, what If I want version 34 or even 33, or don't tell anyone but maybe version 32 as well! Or, I want the developer pre-release and its not here!

 - A.  Following upstream just below the dev release is the easiest to maintain in my experiences.
This being said, if your a diehard for version's 33/34 cause your distro only has version Xyz in its repos, then you can easily make those versions with this kit work for yourself with a few modifications and a little effort. It should be quite easy to rebuild and go back to the previous 2 to meet your specifications. We won't talk about those older versions! Building new releases should just be a matter of changing the hash, testing and making sure your dependencies haven't changed, updated them in BR if so.

***
