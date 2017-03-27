By defualt, the picroft unit will check for updates at two seperate times:
* On boot
* If plugged in at night. 


To edit these:

**To have Picroft not check for updates at boot**

Edit the auto_run.sh file and comment out the check for updates section with a '#'
```
nano auto_run.sh
```

In the section that says: 
```
   # First, force an upgrade if one is available
   if ping -q -c 1 -W 1 google.com >/dev/null 2>&1
   then
      echo "Checking for updates to Mycroft..."
      sudo apt-get update -o Dir::Etc::sourcelist="sources.list.d/repo.mycroft.ai.list" \
                     -o Dir::Etc::sourceparts="-" -o APT::Get::List-Cleanup="0"
      sudo apt-get install --only-upgrade mycroft-core mimic -y
   fi
   echo ""
   echo "========================================"
   python -c "import mycroft.version; print 'Mycroft Core Version: '+mycroft.version.CORE_VERSION_STR"
   echo "========================================"
```
comment out all lines or delete. To comment them out, copy and paste the following:

```
   # First, force an upgrade if one is available
   #if ping -q -c 1 -W 1 google.com >/dev/null 2>&1
   #then
      #echo "Checking for updates to Mycroft..."
      #sudo apt-get update -o Dir::Etc::sourcelist="sources.list.d/repo.mycroft.ai.list" \
                     -o Dir::Etc::sourceparts="-" -o APT::Get::List-Cleanup="0"
      #sudo apt-get install --only-upgrade mycroft-core mimic -y
   #fi
   #echo ""
   #echo "========================================"
   #python -c "import mycroft.version; print 'Mycroft Core Version: '+mycroft.version.CORE_VERSION_STR"
   #echo "========================================"
```



**To have Picroft not auto-update or update at a different time**

Edit the cron jobs for the root user
```
sudo crontab -u root -e
```

You can either comment out the one line or change the time. By default, it's a 4 AM UTC time. The line is as follows:
```
0 4 * * *  /usr/bin/apt-get update  >> /var/log/mycroft-update.log  && /usr/bin/apt-get install --only-upgrade mycroft-core mimic -y  >> /var/log/mycroft-update.log
```