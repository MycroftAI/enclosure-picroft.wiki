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

#  To send audio out through Bluetooth

## To enable Bluetooth
1.  Edit the /etc/mycroft/mycroft.conf file
	1. Add "port": "/dev/ttyAMA1" to the enclosure settigns
## To setup the conenction
1.  Using `bluetoothctl -a`
	1.  Agent on
	2.  Scan on
	3.  Note the speaker address
	4.  Pair Adddress
	5.  Trust address
	6.  Connect address
## To enable auto connect
1.  In the /usr/local/sbin folder create 1 file
	1. startBTAudio.sh

		    #!/bin/sh
		    echo "connect BTSPEAKERADDRESS" | bluetoothctl -a
		    echo "exit" | bluetoothctl -a
2.  In the /etc/systemd/system folder Create 2 files
	1.  BTSpeaker.service

            [Unit]
            Description=Bluetooth Speaker Auto Connect
            
            [Service]
            Type=simple
            ExecStart=/usr/local/sbin/startBTAudio.sh
	2.  BTSpeaker.timer

		     [Unit]
		     Description=Run BTSpeaker Service After 30s	
	
		     [Timer]
		     OnBootSec=30s
		     Unit=BTSpeaker.Service	
	
		     [Install]
		     WantedBy=multi-user.target
3.  Run `systemctl enable BTSpeaker.timer`

## Connecting to audio
1.  Install pulseaudio-module-bluetooth
2.  Run `pacmd list-sinks`
	1.  Note the bluetooth sink name
2.  Edit /etc/pulse/default.pa
	1. Add `set-default-sink SINKNAME`
	2. Add `load-module module-native-protocol-unix auth-anonymous=1 socket=/tmp/pulse-socket`
3.  Edit /home/mycroft/.config/pulse/client.conf
	1.  Add `default-server = unix:/tmp/pulse-socket`
4.  Edit /etc/mycroft/mycroft.conf
	1.  Set default_wav_cmdline to "aplay -Dpulse %1"
	2.  Set default_mp3_cmdline to "mpg123 -o pulse %1"
5.  Reboot and test