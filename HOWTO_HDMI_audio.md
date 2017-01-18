# How to send audio out the HDMI cable

1. Either connect a keyboard/monitor or SSH to 'picroft'.  By default the user is 'pi' with password 'raspberry'
2. Run: `nano auto_run.sh`
3. Add a # in front of the line `sudo amixer cset numid 3 "1"` to comment it out
4. Remove the # at the start of the line `sudo amixer cset numid 3 "2"`
5. Reboot!

Audio should now play out your TV or monitor with speakers.