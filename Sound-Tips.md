Most often the sound cards should be detected and auto-configured properly.

If your not getting any sound or cant increase your volume level in mythtv , try using alsamixer to set your levels, then save them
with 'alsactl store'

If you get any errors trying to use alsamixer, see what your sound card default is and set it with a /etc/asound.conf
This happens sometimes when a sound card isn't detected as card0 and ends up showing as another higher number, to correct it.

<code>
cat /proc/asound/cards
</code>
then once you get your card#, create a /etc/asound.conf such as:
<code>
defaults.pcm.card 1
defaults.ctl.card 1
</code>

Then run alsamixer again, and set your levels, save with:
<code>
alsactl store
</code>