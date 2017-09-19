## **Since v1.2.12, Hello-IT has KeepAlive Enabled by default!**

### **Since v1.2, Hello-IT is distributed as a package.**

If you want to enable KeepAlive feature, you must execute this script as root after the package installation.

```
#!/bin/bash

/usr/libexec/PlistBuddy -c "Set :KeepAlive true" /Library/LaunchAgents/com.github.ygini.hello-it.plist

while read shortname
do
    uid=$(id -u "$shortname")

    if [ -n "$uid" ]
    then
        /bin/launchctl asuser "$uid" /bin/launchctl unload /Library/LaunchAgents/com.github.ygini.hello-it.plist
        /bin/launchctl asuser "$uid" /bin/launchctl remove com.github.ygini.hello-it
        /bin/launchctl asuser "$uid" /bin/launchctl load /Library/LaunchAgents/com.github.ygini.hello-it.plist
    fi
done < <(ps aux | grep "MacOS/[F]inder" | awk '{print $1}')

exit 0
```

This script will update the LaunchAgent settings and restart every Hello-IT instance started for every local users.