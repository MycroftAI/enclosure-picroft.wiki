Follow this script to generate the base Picroft installation.  At the end of this script you can snapshot the system in order to produce a Picroft image file.

In this document, items that look like `this` are typed at the keyboard on your Raspberry Pi.

# Requirements

* Raspberry Pi 3
* 4 GB microSD card
* Keyboard
* HDMI monitor/cable
* Ethernet cable, network connection
* Computer for burning/creating SD images, using tools like `dd` under Linux or [dotNet Disk Imager](https://sourceforge.net/projects/dotnetdiskimager/) under Windows


***
# Procedure


#### Create basic image and set operating system options
- Burn Raspian Lite image to the microSD card. Last used:  [Raspian Stretch Lite](https://www.raspberrypi.org/downloads/raspbian/)
  Note: More recent images can be used, but they may no longer fit on a 4 GB microSD.
- Install microSD into Raspberry Pi, plug in network cable, keyboard and monitor and power up
- Log in using username `pi` and password `raspberry`
- `sudo raspi-config` then follow their menu prompts.\
   _**Note**: Menu prompt numbers vary if you use a different base Raspian image_
   - '2 Hostname'\
      --> Enter: `picroft`
   - '3 Boot Options'\
      --> 'B1 Desktop / CLI'\
      --> 'B2 Console Autologin'
   - '3 Boot Options'\
      --> 'B2 Wait for Network at Boot'\
      --> 'No'\
      --> 'Ok'
   - '4 Localisation Options'\
      --> 'I3 Change Keyboard Layout'\
      --> 'Generic 101-key PC'\
      --> 'Other'\
      --> 'English (US)'\
      --> 'English (US)'\
      --> 'The default for the keyboard layout'\
      --> 'No compose key'
   - '7 Advanced Options'\
      -->'A1 Expand Filesystem'

Finish and allow the reboot

#### Enable ssh server to run by default and then start it
- `sudo systemctl enable ssh.service`
- `sudo systemctl start ssh.service`

**********************************************************************************
_OPTIONAL: Connect via SSH to simplify copy/pasting commands from here on out_\
- `sudo nano /etc/wpa_supplicant/wpa_supplicant.conf`\
- 'At the end of .conf file input the following with your network information'\
- <pre>network={
           ssid="_your network ssid_"
           psk="_your network password_"
      }</pre>
***********************************************************************************
#### Connect to Mycroft repos and pull down current image[edit]

- Plug in network cable (if not already)
- `sudo apt-get update`
- `sudo apt-get install apt-transport-https -y`
- `sudo apt-get install dirmngr -y`
- `sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys F3B1AA8B`
- `sudo bash -c 'echo "deb http://repo.mycroft.ai/repos/apt/debian debian main" > /etc/apt/sources.list.d/repo.mycroft.ai.list'`
- `sudo apt-get update`
- `sudo apt-get install mycroft-core -y`

#### Install git (for Mycroft Skill Manager, etc)
- `sudo apt-get install git -y`

#### Install vim (for Arron's general health and well being)
- `sudo apt-get install vim-tiny -y`

#### Create CRON job to auto-update at 4am (GMT) nightly
- `sudo crontab -e`
- Select '2' from the list to pick 'nano' as the default editor
- add the following at the bottom of the CRON file:

  <pre>0 4 * * *  /usr/bin/apt-get update  >> /var/log/mycroft-update.log  && /usr/bin/apt-get install --only-upgrade mycroft-core mimic -y  >> /var/log/mycroft-update.log</pre>

#### Add initial config for platform detection
- `sudo mkdir /etc/mycroft`
- `sudo nano /etc/mycroft/mycroft.conf` and add the following:

   <pre>{
     "play_wav_cmdline": "aplay -Dhw:0,0 %1",
     "play_mp3_cmdline": "mpg123 -a hw:0,0 %1",
     "enclosure": {
        "platform": "picroft",
        "update": true,
        "test": false
     },
     "tts": {
        "module": "mimic",
        "mimic": {
           "voice": "ap",
           "path": "/usr/local/bin/mimic"
        }
     }
   }</pre>

#### Add Picroft components
- Copy [enclosure-picroft](https://github.com/MycroftAI/enclosure-picroft/tree/master/home/pi) contents into /home/pi/ subdirectory.\
  **NOTE:** _This will overwrite the default .bashrc, which is intended.  It just adds a call to auto_run.sh and enables the_ `ll` _alias._
- `sudo apt-get install subversion -y` (yes, subversion)
- `cd /home`
- `svn export --force https://github.com/MycroftAI/enclosure-picroft/trunk/home/pi`
- `cd pi`
- `ln -s /opt/mycroft/skills/ /home/pi/skills`
- `sudo chmod +x *.sh`
- `sudo chmod +x ~/bin/*`

#### If SSH was used, remove your network information
- `sudo nano /etc/wpa_supplicant/wpa_supplicant.conf`
- 'Remove your network information at the end of .conf file'
- remove-> <pre>network={
              ssid="_your network ssid_"
              psk="_your network password_"
      }</pre>

#### Clear the Bash History
- `history -c`
- `history -w`
- `sudo shutdown now`

***

At this point the microSD card can be read to create a new .IMG file.


#### Possible errors

You might get a problem with python not having the ssl-module installed if you follow this setup.
You will then not be able to install module though pip, which makes installing just about impossible.
The only way I could solve this was by building my own python, which I would not recommend. Be sure to install libssl-dev first. See instructions on http://www.iot4pi.com/en/raspberry-pi-update-to-python-2-7-9/