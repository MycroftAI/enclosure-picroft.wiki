If you want to help us test the next release early, swap your source on your Raspberry Pi! 
NOTE: It's the same as the dev branch on github for mycroft-core

Change your /etc/apt/sources.list.d/repo.mycroft.ai.list file to one of these options:

By default it points to:

```
deb http://repo.mycroft.ai/repos/apt/debian debian main
```

if you want to be a pal and try the unstable (aka beta) version, edit the above to say:
```
deb http://repo.mycroft.ai/repos/apt/debian debian-unstable main
```