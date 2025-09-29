### Decide if its worth it to have a separate build for rpi2 than the 3's , this is about cortex-a7 vs cortex-a53 
1. Is this NOT mostly a kernel thing even thought the compiler allows tune to the specific model, 

2. is it worth it to keep them separated? By analogy: These are not apples and oranges comparably, but apples and other apples not quite as ripe.

3. Will they need to share a a7 or a53 configuration? Can i tune to a53 without the rpi2/a7 having issues?
I'm guessing i would need to tune for a7 alone and miss out on the -mtune cortex53 opts.

4. What is the greatest downside of combining them?

     Possibly test and see if I can tell a difference. The higher cpu freq of rpi3 is going to skew my perceptions on this a lot, so will need some kinda of scientific test I suppose. 

I feel like these are questions builders answered on br/gentoo/lfs and others, decades ago.
Where will I draw the compromise line with my version of embedded with this? If i do this, how far will i take this? All the way through
the rpi5 running with a cortex-a7 kernel?.... Writing this out helps me see the bigger picture, I can already tell that if did cross into this an implement it, my embedded will work like most other full distros, common kernel and userland sharing the least common tuning denominators for compatibility.
