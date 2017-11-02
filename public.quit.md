# Function description

## Goal

This function send the `terminate` command to Hello-IT to quit it. On a default configuration, Hello-IT will quit and as described in [[Hello IT as an LaunchAgent]], the system will automatically restart it.

## Settings

No settings available. The name of the menu item is defined by a strings file inside the plugin.

If your language isn't supported at this time, please, improve the project and [add your localization](https://github.com/ygini/Hello-IT/tree/master/src/Plugins/Quit/Quit).

## Sample settings

```
<dict>
	<key>functionIdentifier</key>
	<string>public.quit</string>
</dict>
```

# More informations

## Main implementation

The main implementation of this function is made in the Quit plugin from the main project.