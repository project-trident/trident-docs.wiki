# Lenovo Laptops

## Audio Devices Missing
If the pulseaudio mixer only reports a "dummy" output device available, then the audio device order may need to be reversed.

**Solution:** Run as root: `echo "options snd_hda_intel index=1,0" >> /etc/modprobe.d/alsa.conf`then reboot the computer.
