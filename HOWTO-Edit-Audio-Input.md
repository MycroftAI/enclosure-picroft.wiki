NOTE, Work in progress, feel free to add or change any of the below depending on what your configuration is. This is an attempt to help configure mic input on the Raspberry Pi, but isn't all inclusive. Literally, there are at least 5 different ways to do this. 

## The recommended way to configure your mic on the pi if you are running into issues:  

Use Pulse Audio:  

Run this command: 
``` 
    pacmd list-sources
```
To see what devices are acting as mics on your Pi. Scroll using Page Up and Page Down. Once you see your device, note the number. 

_Note_: The Blue Snowball is not detected on plugin by Pulse Audio, but if you reboot, it works. If you're mic doesn't show up with pacmd list-sources, try rebooting.  

To swap out the default source, use: 
```
    pacmd set-default-source 1  
```

With 1 being whatever number was listed next to your device.  




## Alternatives
Using Alsa configuration: (NOTE: Not recommended. Using Pulse Audio above is the best)
Helpful commands

    alsamixer  

Shows you all sound devices and helps confirm whether or not they are working (and detected).

A non-graphical way:

To see all the audio devices you have, try the command:
```
arecord -L
```
You can edit this via mycroft.conf file

NOTE: Be careful when editing the .conf files.

Add a line at the end as follows:

     "listener": {  
        "device_index":0  
    }  

Make sure to set the device number to the correct device.  

