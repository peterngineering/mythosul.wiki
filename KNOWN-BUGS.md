### _**"On First Boot/Connection exits mythtv frontend with segfault after it chooses the backend"**_
My setup triggers a situation where the frontend exits, sometimes clean, sometimes not, right after 
the first connection and it populates the config.xml. This means you have to reboot after it does that or
login and start /etc/init.d/S99mythfrontend
*I want to work this out instead of making a autorestart procedure.*

Sometimes it connects on first boot then you can search and or/input a ip/hostname or it just finds it with UPnP
and comes right backup. But this isn't typical, most often that first run it exits. I will build with dbus later and see if it makes a difference. A full debug enabled build is slated too, so then i should be able to get full error messages.

1. I tested using a pre-staged config.xml, no change.
2. Made sure mythconfigdir is set, no change. I think this applies to the $HOME var needing set first too.

Once the frontend writes out the config.xml ip/hostname and UPnP  you wont likely see this specific seg again on subsequent boots.


***




### _**"Look up Metadata - Status: Queued"**_
*This option should be honored from the mythtv-setup process but it appears to not always apply.*

showing up in logs and web status, even though you may have not choose or you may have un-selected that option.  This may be something that is hardcoded into mythtv as a preset for the database templating. TBD


I will include a couple scripts soon in:

         /home/mythtv/bin

that can be used to toggle the settings for this in the database.
*ofc a backup of mythconverg will need to be made prior to using.


***
***


### Tinkerboard has no sound,but audio devices present. Comparing to Debian builds.
<code>

$ lsmod
Module                  Size  Used by    Not tainted
cfg80211              614400  0 
snd_usb_audio         221184  2 
snd_hwdep              16384  1 snd_usb_audio
snd_soc_simple_card    20480  0 
snd_soc_rockchip_i2s    24576  0 
snd_usbmidi_lib        28672  1 snd_usb_audio
snd_soc_simple_card_utils    20480  1 snd_soc_simple_card
snd_rawmidi            28672  1 snd_usbmidi_lib
snd_soc_core          172032  3 snd_soc_simple_card,snd_soc_rockchip_i2s,snd_soc_simple_card_utils
rk_crypto              24576  0 
rockchipdrm            81920  4 
ac97_bus               16384  1 snd_soc_core
mc                     36864  1 snd_usb_audio
snd_pcm_dmaengine      16384  1 snd_soc_core
snd_pcm                90112  5 snd_usb_audio,snd_soc_simple_card_utils,snd_soc_core,snd_pcm_dmaengine
dw_mipi_dsi            20480  1 rockchipdrm
panfrost               61440  2 
md5                    16384  1 rk_crypto
analogix_dp            36864  1 rockchipdrm
sha256_generic         16384  1 rk_crypto
snd_timer              28672  2 snd_pcm
libsha256              16384  1 sha256_generic
dw_hdmi                36864  1 rockchipdrm
drm_shmem_helper       20480  1 panfrost
sha1_generic           16384  1 rk_crypto
snd                    57344  9 snd_usb_audio,snd_hwdep,snd_usbmidi_lib,snd_rawmidi,snd_soc_core,snd_pcm,snd_timer
crypto_engine          16384  1 rk_crypto
drm_dma_helper         16384  1 rockchipdrm
libdes                 28672  1 rk_crypto
nvmem_rockchip_efuse    16384  0 
gpu_sched              28672  1 panfrost
soundcore              16384  1 snd
rockchip_saradc        16384  0 
rtc_rk808              16384  1 
pwm_rockchip           16384  0 
clk_rk808              16384  0 

$ ls /sys/module/sn
snd/                        snd_pcm_dmaengine/          snd_soc_rockchip_i2s/       snd_timer/                  snps_udc_core/
snd_hwdep/                  snd_rawmidi/                snd_soc_simple_card/        snd_usb_audio/              snps_udc_plat/
snd_pcm/                    snd_soc_core/               snd_soc_simple_card_utils/  snd_usbmidi_lib/

$ ls -al /dev/snd/*
crw-rw----    1 root     audio     116,   7 Oct  5 01:50 /dev/snd/controlC0
crw-rw----    1 root     audio     116,   3 Oct  5 01:50 /dev/snd/pcmC0D0c
crw-rw----    1 root     audio     116,   2 Oct  5 01:50 /dev/snd/pcmC0D0p
crw-rw----    1 root     audio     116,   5 Oct  5 01:50 /dev/snd/pcmC0D1c
crw-rw----    1 root     audio     116,   4 Oct  5 01:50 /dev/snd/pcmC0D1p
crw-rw----    1 root     audio     116,   6 Oct  5 01:50 /dev/snd/pcmC0D2p
crw-rw----    1 root     audio     116,  33 Oct  5 01:50 /dev/snd/timer

/dev/snd/by-id:
total 0
drwxr-xr-x    2 root     root            60 Oct  5 01:50 .
drwxr-xr-x    4 root     root           220 Oct  5 01:50 ..
lrwxrwxrwx    1 root     root            12 Oct  5 01:50 usb-Generic_USB_Audio_201405280001-00 -> ../controlC0

/dev/snd/by-path:
total 0
drwxr-xr-x    2 root     root            60 Oct  5 01:50 .
drwxr-xr-x    4 root     root           220 Oct  5 01:50 ..
lrwxrwxrwx    1 root     root            12 Oct  5 01:50 platform-ff500000.usb-usb-0:1:1.0 -> ../controlC0

alsactl info
#
# Sound card
#
- card: 0
  id: Audio
  name: USB Audio
  longname: Generic USB Audio at usb-ff500000.usb-1, high speed
  driver_name: USB-Audio
  mixer_name: USB Mixer
  components: USB0bda:481a
  controls_count: 15
  pcm:
    - stream: PLAYBACK
      devices:
        - device: 0
          id: USB Audio
          name: USB Audio
          subdevices:
            - subdevice: 0
              name: subdevice #0
        - device: 1
          id: USB Audio
          name: USB Audio #1
          subdevices:
            - subdevice: 0
              name: subdevice #0
        - device: 2
          id: USB Audio
          name: USB Audio #2
          subdevices:
            - subdevice: 0
              name: subdevice #0
    - stream: CAPTURE
      devices:
        - device: 0
          id: USB Audio
          name: USB Audio
          subdevices:
            - subdevice: 0
              name: subdevice #0
        - device: 1
          id: USB Audio
          name: USB Audio #1
          subdevices:
            - subdevice: 0
              name: subdevice #0




</code>

<img width="940" height="450" alt="tinkerAlsamixer" src="https://github.com/user-attachments/assets/4d57c283-7361-4e08-bbe6-4b300f064e64" />

