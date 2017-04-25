# Connect to WPA2 Enterprise Wifi with MSCHAPV2 auth

1. First you want to run the following command to get a hashed version of your pw:

```
echo -n your_password| iconv -t utf16le | openssl md4
```

This will use the NTLM hash which is a 16 bit MD4 hash.  Make sure to copy this as we will need it for step 2.

2. Next you will want to do the following commands:

```
cd /etc/wpa_supplicant
sudo nano wpa_supplicant.conf
```

You will want to add the following section to the bottom of this file, replace the ssid with your SSID, replace the identity with your user name, and finally insert your hash pw after the hash: in the output below.  Hit cntrl+o to save, and cntrl+x to exit, then reboot the pi and if everything is right you will be connected to your new wifi connection.

```
network={
    ssid="ssid network name"
	priority=1
	proto=RSN
	key_mgmt=WPA-EAP
	pairwise=CCMP
	auth_alg=OPEN
	eap=PEAP
	identity="user_name"
	password=hash:hash_key_here
	phase1="peaplabel=0"
	phase2="auth=MSCHAPV2"
}
```