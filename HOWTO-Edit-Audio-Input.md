NOTE, Work in progress, feel free to add or change any of the below depending on what your configuration is.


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

