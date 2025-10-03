***These are not my preferred communications, but I understand some may have 'concerns'.***

***

***

Q. Uh Mr. Pete. I'm like totally embarrassed for you right now so much. You seem to have built a kit of fossils, I'm blown away that it runs at all, if it does! I don't like how you have built this, you left out the best parts; X and part Y, can I build my own REAL version that actually works right with the tools everyone except you 'evidently' expect? None really uses stuff like you do, since like in my grandpapa's day(the 1970's), I'm pretty sure!

A. OFC you can rebuild your own Perfect One!: See Wiki Section: [DYI](https://github.com/peterngineering/mythosul/wiki/DYI-Rebuilding-your-own-version) 


***


Q. You seem to have forgotten Systemd and Network Manager, how could you have done this in todays modern world of greatness that has solved all problems, except your's ofc. You do realize its like 2025 do you not?

A. I didn't forget them. I have built those and I'm testing them as well, they are not included in these embedded builds, for now. You may rebuild/fork and include them as you see fit. Also; See Wiki Section: [Wifi](https://github.com/peterngineering/mythosul/wiki/Wifi)
I may enable systemd/networkmanager on future builds down the road.

***


Q. What about keeping the frontend running,  without using systemd?

A. 
* Firstly, if it's crashing the whole frontend that much, we should have you run a debug build and look into that.
* Then consider that mythtv has a good design where that the mythfrontend runs sub-processes, so for example when a video playback errors for whatever reason, it should only kill playback and kick you back to the menu. Now if the menu(main process) dies too, that's a problem needs resolving and restarting over and over for that doesn't really address issues, and making it easier to restart without addressing issues is not what I prefer.

***

Q. You have included only mythtv-35 fixes using a snapshot from a commit, what If I want version 34 or even 33, or don't tell anyone but maybe version 32 as well! Or, I want the developer pre-release and its not here!

A. Following upstream just below the dev release is the easiest to maintain in my experiences.
This being said, if your a diehard for version's 33/34 cause your distro only has version Xyz in its repos, then you can easily make those versions with this kit work for yourself with a few modifications and a little effort. It should be quite easy to rebuild and go back to the previous 2 to meet your specifications. We won't talk about those older versions! Building new releases should just be a matter of changing the hash, testing and making sure your dependencies haven't changed, updated them in BR if so.

***

Q. I see only version X and Y to download. How about all the other hardware? Why did you not just leave their configs in?

A. I would prefer to put in configs and board support as I build them or preferably after others have built them then request I merge them in.