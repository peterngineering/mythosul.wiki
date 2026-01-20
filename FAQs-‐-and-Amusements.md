***

Q. Why not build 64bit releases for the rpi3/4/5?

A. Those are 32/64bit capable units. The videocore hardware is still 32bit, for the purposes of this project it is simpler to keep all in sync at 32bit until a 64 GPU is released, perhaps rpi6/7 ??
I expect eventually a 64 bit GPU will be released or users will start using adapters more eGPUs, I will reconsider a 64bit build at a later time if things change.

Q. You have included only mythtv-35 fixes using a snapshot from a commit, what If I want version 34 or even 33, or don't tell anyone but maybe version 32 as well! Or, I want the developer pre-release and its not here!

A. Following upstream just below the dev release is the easiest to maintain in my experiences.
This being said, if your a diehard for version's 33/34 cause your distro only has version Xyz in its repos, then you can easily make those versions with this kit work for yourself with a few modifications and a little effort. It should be quite easy to rebuild and go back to the previous 2 to meet your specifications. We won't talk about those older versions! Building new releases should just be a matter of changing the hash, testing and making sure your dependencies haven't changed, updated them in BR if so.

***

Q. I see only version X and Y to download. How about all the other hardware? Why did you not just leave their configs in?

A. I would prefer to put in configs and board support as I build them or preferably after others have built them then request I merge them in.