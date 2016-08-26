1.** WARNING: soft rlimits too low. Number of files is 256, should be at least 1000
```
Try: "$ ulimit -n 1024 && mongo" or "$ launchctl limit maxfiles 1024 1024"
For permanent setting: adding "launchctl limit maxfiles 1024 1024" to file '/etc/launchd.conf'
```
Reference: https://tech.enekochan.com/en/2013/12/08/warning-soft-rlimits-too-low-in-mongodb-with-mac-os-x/