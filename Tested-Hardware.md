FOR NOW: Only working on 32bit capable RPi's
## Tested/Working:
***
### Rpi2 "Quad-Core" Cortex-a7 models

***

### Rpi3(also includes RPI02W RPi3A) all these are Cortex-a53 models. I have not tested a RPI02W, but i assume it will work.
***

### Rpi4 a Cortex-a72
*Runs good and looks good. 
<code>
2025-10-06 18:37:53.799059 I  OpenGL: OpenGL vendor        : Broadcom
2025-10-06 18:37:53.799064 I  OpenGL: OpenGL renderer      : V3D 4.2.14
2025-10-06 18:37:53.799070 I  OpenGL: OpenGL version       : OpenGL ES 3.1 Mesa 24.0.9
2025-10-06 18:37:53.799076 I  OpenGL: Qt platform          : eglfs
2025-10-06 18:37:53.799091 I  OpenGL: EGL display          : Yes
2025-10-06 18:37:53.799096 I  OpenGL: Qt OpenGL module     : OpenGL ES
2025-10-06 18:37:53.799101 I  OpenGL: Qt OpenGL format     : OpenGLES 3.1
2025-10-06 18:37:53.799106 I  OpenGL: Qt OpenGL surface    : RGBA: 8:8:8:0 Depth: 0 Stencil: 0
2025-10-06 18:37:53.799112 I  OpenGL: Max texture size     : 4096
2025-10-06 18:37:53.799120 I  OpenGL: Shaders              : Vertex,Fragment,Compute
2025-10-06 18:37:53.799125 I  OpenGL: 16bit framebuffers   : No
2025-10-06 18:37:53.822657 I  OpenGL: Initialised MythRenderOpenGL
</code>

<img width="611" height="310" alt="mythosu-rpi4-build41" src="https://github.com/user-attachments/assets/cbfdcedf-8525-4573-8b5b-3698acf624e6" />

***

### Tinkerboard Cortex-A17 (onboard wifi not included still, but the major usb ones should work)
*The tinker build was challenging, but worth the effort, it's fast and looks good!
<code>
2025-10-06 17:40:08.182731 I  OpenGL: OpenGL vendor        : Mesa
2025-10-06 17:40:08.182816 I  OpenGL: OpenGL renderer      : Mali-T760 (Panfrost)
2025-10-06 17:40:08.182883 I  OpenGL: OpenGL version       : OpenGL ES 3.1 Mesa 24.0.9
2025-10-06 17:40:08.182942 I  OpenGL: Qt platform          : eglfs
2025-10-06 17:40:08.183067 I  OpenGL: EGL display          : Yes
2025-10-06 17:40:08.183138 I  OpenGL: Qt OpenGL module     : OpenGL ES
2025-10-06 17:40:08.183201 I  OpenGL: Qt OpenGL format     : OpenGLES 3.1
2025-10-06 17:40:08.183260 I  OpenGL: Qt OpenGL surface    : RGBA: 8:8:8:0 Depth: 0 Stencil: 0
2025-10-06 17:40:08.183337 I  OpenGL: Max texture size     : 8192
2025-10-06 17:40:08.183424 I  OpenGL: Shaders              : Vertex,Fragment,Compute
2025-10-06 17:40:08.183495 I  OpenGL: 16bit framebuffers   : Yes
2025-10-06 17:40:08.416644 I  OpenGL: Initialised MythRenderOpenGL
</code>

 <img width="670" height="294" alt="mythosu-tinker-build41" src="https://github.com/user-attachments/assets/060abbee-77b8-4e73-8e79-ad9c40e5a261" />



***

Tested/ and NOT Working WELL:
    The original RPi0/0w
    Too slow with only 1 core and half the ram to work properly with VC4(so far) While it did work with the 
    older stack(omx) with SDTV, the overhead has changed for it with VC4. It's just too tight,
    I dont think any headroom would be left for stressful times even if I did get it working.

    I suppose a case could be made for using it for non video playback purposes though, 
    like mythmusic, maybe mythgame, but I want at least SDTV working before I will ship
     a release for the arm6 and so far its just too slow.


I'm hoping for good results when I do test a Rpi02W, which is really a pi3 with half the memory and limited usb.
If it doesnt work right away that will lead me down the path of memory tuning.


