***

Q. How are you doing this on your own, are you a computer scientist? Is is not easier to collaborate?
 - A. I have long term experience with Linux. That plus a lot of 'Trial and error+ experimentation, repeat'. 
  - I'm not a computer scientist. _**Genius is 1% talent and 99% percent hard work. Albert Einstein**_

  - I'm open to collaboration. It's hard to be noticed and get attention on individual projects. 
            - Interest seems to be low on my projects, which doesn't surprise me that much given the sheer number of github projects.
            - Everyone and their grandmother has a github site nowadays it seems.
                  -It's been my unscientific observation(s):
              - Many modern mainstream developers are clicky, shy, skidish, and tribal.
              - Many prefer to work alone.
              - The word community seems to mean more than one might expect, a lot unsaid is between the lines.
                    Read the book. 'The_Cathedral_and_the_Bazaar' by E. Raymond 
              - Open Source Developers often shy away from projects with 'unknowns' out of feel of 'community' backlash.
                  As if they would hate to make some error or that it could ruin their careers 'evidently' if they sign on to something that  is not 100% popular or pre-approved.
              - Open Source is very political and intellectualism and ego's are quite a hoot! 
- It's like splinter groups of 'nerds gone wild'.
- Checkout distrowatch.com for the documented list of distros.
Good luck trying to get them to agree on much except they agree they need Linus's kernel. 
- They all want to somehow present they one is more superior in every way than the other, which is comedic at best.
- Have you ever met another nerd that says try distro xyz, ofc your have, every other day!

    Without elaborating more, free/opensource software is very interesting as are the developers and users involved. You will meet all
types of nerds, genius's , promoters, zealots, wanna-a-Be's, know-it-all's, and every other description you can imagine, many competing for some notice/power/spot without making appear they are competing, yet they very much are!

   Try not to let the negative's get you down, many/most are intellectuals with ego's. This is just how competition often works. Even after the social revolution(still going on). They are not feeding the hungry, but yet feeding themselves, all the while 'collaborating with like minded individuals. 


Finding a 'like minded individual' is a very slow touchy process, when it comes right down to it, think of it like
software puberty! :)




Q. Why not build 64bit releases for the rpi3/4/5?

 - A. Those are 32/64bit capable units. The videocore hardware is still 32bit, for the purposes of this project it is simpler to keep all in sync at 32bit until a 64 GPU is released, perhaps rpi6/7 ??
I expect eventually a 64 bit GPU will be released or users will start using adapters more eGPUs, I will reconsider a 64bit build at a later time if things change.

Q. You have included only mythtv-35 fixes using a snapshot from a commit, what If I want version 34 or even 33, or don't tell anyone but maybe version 32 as well! Or, I want the developer pre-release and its not here!

 - A.  Following upstream just below the dev release is the easiest to maintain in my experiences.
This being said, if your a diehard for version's 33/34 cause your distro only has version Xyz in its repos, then you can easily make those versions with this kit work for yourself with a few modifications and a little effort. It should be quite easy to rebuild and go back to the previous 2 to meet your specifications. We won't talk about those older versions! Building new releases should just be a matter of changing the hash, testing and making sure your dependencies haven't changed, updated them in BR if so.

***
