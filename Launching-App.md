You can launch the app using a LaunchAgent installed in `/Library/LaunchAgents/`

Build the file `com.github.ygini.hello-it.plist` and fill it with the following:

```plist
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
  <dict>
    <key>KeepAlive</key>
    <true/>
    <key>Label</key>
    <string>com.github.ygini.hello-it</string>
    <key>ProgramArguments</key>
    <array>
      <string>/Applications/Hello IT.app/Contents/MacOS/Hello IT</string>
    </array>
    <key>RunAtLoad</key>
    <true/>
  </dict>
</plist>
```

If you want users to be able to quit Hello IT, feel free to remove the two lines labeled:

```plist
<key>KeepAlive</key>
<true/>
```

Otherwise, the app will re-launch for users.

## Note

The LaunchAgent above assumes Hello IT is installed in `/Applications`