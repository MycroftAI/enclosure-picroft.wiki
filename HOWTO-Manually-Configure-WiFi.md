Manually configure the wifi.

It isn't too difficult if you have the Pi2 plugged in to a keyboard and HDMI monitor:

Hit Ctrl+C to get to the command line
Type: sudo nano /etc/wpa_supplicant/wpa_supplicant.conf
Arrow-key down to the bottom of the file and enter something like this:
```
    network={
            ssid="MyNetworkSSID"
            psk="mypassword"
    }
```
(of course, use your own SSID and password :)

Hit Ctrl+X to exit and Y,Enter to save your change.
Type: sudo reboot now