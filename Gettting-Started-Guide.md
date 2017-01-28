**Guide for Getting Started with Picroft, or Mycroft running on a Raspberry Pi!**

# Hardware needed for this process:
* Raspberry Pi 3
* At least 8GB Micro SD Card (the image size is right at 4GB, but we recommend extra space to add more skills)
* Wired speakers plugged into the 3.5mm Audio Out jack
* USB Microphone (see [[Hardware]])

NOTE: To setup a Wifi connection you will also need access to a computer, tablet, or smart phone.

Optional:
* USB keyboard
* HDMI monitor/TV


# Instructions

### Step 1: Download the image file
Download the latest .img file

[![Download img](https://github.com/MycroftAI/enclosure-picroft/raw/master/Download-Now-Button-Blue-PNG.png "Download img") Picroft 0.8](https://rebrand.ly/Picroft-0_8)

### Step 2: Write image to a microSD card
There are instructions on the link above for Windows, but if you’re using another operating system, check out these guides on Raspberry Pi’s site:

  [Linux instructions](https://www.raspberrypi.org/documentation/installation/installing-images/linux.md)

  [Mac OSX  instructions](https://www.raspberrypi.org/documentation/installation/installing-images/mac.md)

  [Windows instructions](https://www.raspberrypi.org/documentation/installation/installing-images/windows.md)

NOTE: For Windows users, the Win32 Disk Imager tool described in their instructions works fine, but we recommend using [dotNet Disk Imager](https://sourceforge.net/projects/dotnetdiskimager/).

### Step 3: Insert in Raspberry Pi and boot it up
Once your image is written, pop it out and insert it in the microSD slot on the Raspberry Pi.  Plug in your microphone, speakers and the optional monitor and keyboard, then power it up.

### Step 4: Follow audible prompts to connect your Picroft to a Wireless Network 
Picroft requires an internet connection.  If you are not connecting your Raspberry Pi with Ethernet, you will need to establish a Wifi connection.

When your Picroft boots it will look for a network connection and will prompt you to setup a Wifi connection if none is found. We would recommend a monitor and keyboard for this, but it’s not absolutely necessary.

1. Use your phone, tablet or laptop to connect to a network with the name (SSID) of MYCROFT
2. When prompted for a password, enter `MYCROFT1`
3. Once connected, use a browser on that device to connect to http://start.mycroft.ai
4. Follow the prompts there to select the network and enter your password.  Don't worry, your password never leaves the Raspberry Pi (you can see exactly what we are doing [here](https://github.com/MycroftAI/mycroft-core/tree/dev/mycroft/client/wifisetup) -- yay open source!)

### Step 5: Pair with your account
Mycroft needs to be paired with your account for personalization.  It will prompt you to visit https://home.mycroft.ai and enter the six-character code to establish this pairing.

### Step 6:  Enjoy!
That’s it! You now have a fully functional Picroft. Feel free to use it as a stand-alone assistant or hook it up to a monitor and keyboard and get to developing right there.  SSH is also enabled by default, so you can remotely connect to it and skip the monitor -- just say "Hey Mycroft, what is your IP Address?"

If you do want to use it with a keyboard and monitor, it’s essentially a Raspbian JessieLite image with Mycroft pre-installed, so a terminal-only client. This means anything you can do on Raspbian JessieLite you can do here; download other packages, get it running as a server...