NOTE, Work in progress, feel free to add or change any of the below depending on what your configuration is.


To see all the audio devices you have, try the command:
```
arecord -L
```


You can then edit the default output and input using amixer. For example, you can swap the audio output to the HDMI following this guide [HOWTO_HDMI_audio](https://github.com/MycroftAI/enclosure-picroft/wiki/HOWTO_HDMI_audio).

To edit the input, you should be able to change the number similarly. 

The device for input is device 1. TO see all devices, run:
```
amixer controls
```
This will list all amixer devices. Device 1 is the volume in. To swap which physical device maps to here:
```
sudo amixer cset numid 1 "1"
```

Where the number in quotes is whatever amixer controls listed as your physical device. 

If this works, then you can add that command to the auto_start.sh script via:
```
nano auto_run.sh
```
similar to this guide:
[HOWTO_HDMI_audio](https://github.com/MycroftAI/enclosure-picroft/wiki/HOWTO_HDMI_audio).


##Alternative Method that edits via mycroft.conf file

NOTE: Be careful when editing the .conf files.

Add a line at the end as follows:

     "listener": {  
        "device_index":0  
    }  

Make sure to set the device number to the correct device.  

