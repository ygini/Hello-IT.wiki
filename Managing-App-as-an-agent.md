Hello-IT is deployed via a distribution package that automatically take care of the LaunchAgent settings.

The launchd file located at `/Library/LaunchAgents/com.github.ygini.hello-it.plist` is rewritten at each installation and the postinstall script take care to restart all instance of Hello-IT started on the computer, including inactive session when using fast user switching.

At this time, there is no way to opt out of this default behaviour.