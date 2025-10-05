FOR NOW: Only working on 32bit capable RPi's
### Tested/Working:

    Rpi2 "Quad-Core" Cortex-a7 models
    Rpi3(also includes RPI02W RPi3A) all these are Cortex-a53 models. I have not tested a RPI02W, but i assume it will work.
    Rpi4 a Cortex-a72


### Testing/Still Working out issues:

    Tinkerboard
       *DRM & QT Works
        Mythtv playback works. (Audio is present but not yet working). I have to compare this setup to my tinker debian build to see whats missing.



***

Tested/ and NOT Working WELL:
    The original RPi0's
    Too slow with only 1 core and half the ram to work properly with VC4(so far) While it did work with the 
    older stack(omx) with SDTV, the overhead has changed for it with VC4. It's just too tight,
    I dont think any headroom would be left for stressful times even if I did get it working.

    I suppose a case could be made for using it for non video playback purposes though, 
    like mythmusic, maybe mythgame, but I want at least SDTV working before I will ship
     a release for the arm6 and so far its just too slow.


I'm hoping for good results when I do test a Rpi02W, which is really a pi3 with half the memory and limited usb.
If it doesnt work right away that will lead me down the path of memory tuning.


