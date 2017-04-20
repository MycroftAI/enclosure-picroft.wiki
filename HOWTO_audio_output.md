# How to send audio out the HDMI cable

1. Either connect a keyboard/monitor or SSH to 'picroft'.  By default the user is 'pi' with password 'raspberry'
2. Run: `nano auto_run.sh`
3. Add a # in front of the line `sudo amixer cset numid 3 "1"` to comment it out
4. Remove the # at the start of the line `sudo amixer cset numid 3 "2"`
5. Reboot!

Audio should now play out your TV or monitor with speakers.

# To send audio out through USB (thanks to @btotharye for this):

Using USB Audio as Output (works with dual purpose usb mic/speaker combos)

Typically the USB audio should be connected to hwplug:1,0 but to verify run the following:

`aplay -L`

Find the hwplug output for the device you want to use, take this and update the /etc/mycroft/mycroft.conf file accordingly:

"play_wav_cmdline": "aplay -Dhw:0,0 %1" this line now becomes "play_wav_cmdline": "aplay -Dplughw:1,0 %1"

You can now run `./auto_run.sh` to start the program back up and test and ensure the output comes through the USB speakers.