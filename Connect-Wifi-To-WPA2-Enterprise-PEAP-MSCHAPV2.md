# Connect to WPA2 Enterprise PEAP Wifi
There is a script you can run that will ask you for your information and will then update the wpa supplicant file for you.

Run the following commands on the pi from the /home/pi directory.
```
chmod 755 setup_eap_wifi.sh
``` 
```
sudo ./setup_eap_wifi.sh
```
The script will ask you for your SSID, userid, and password.  The password is hashed with md4 and updated in the wpa_supplicant.conf file.

The script will then ask you if you want to reboot, if you type y or yes it will reboot the pi for you and auto connect to wifi on the startup.

Script is currently in PR request and should be approved soon.