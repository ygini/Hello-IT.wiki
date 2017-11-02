# Managing configuration

To configure Hello-IT, you need to provide a config file for the domain com.github.ygini.Hello-IT. It can be deployed via a regular pref file or MDM/MCX settings.

Though MDM or MCX, the "always" mode is recommended for security reasons.

Deployment and management via Chef or Puppet is also possible. Available resources for this kind of deployment are:
* https://github.com/pinterest/it-cpe-cookbooks/tree/master/cpe_helloit

## Configuration test

During your test, you will certainly use a "manual" plist file. If so, do not forget to clear the macOS cache with the following command:

```
killall cfprefsd
```

Also, you will need to understand what's going on in Hello-IT loading system when the result does not match your expectation. Please read the [[Logs]] documentation for that.


# Menu bar look

Regarding the display style in the menu bar, you've two options: text or image.

The application will use _com.github.ygini.Hello-IT_ preferences and look for **title** keys. If the **title** key is present, text based menu item will be generated.

If no **title** key are set, the app will look for an icon. If you want to deploy custom icon for Hello IT, you MUST deploy them at `/Library/Application Support/com.github.ygini.hello-it/CustomStatusBarIcon` and nowhere else.

The old behavior with composite path isn't supported anymore.

Custom image in `/Library/Application Support/com.github.ygini.hello-it/CustomStatusBarIcon` MUST be in png file format and MUST use the following names:
* statusbar.png
* statusbar@2x.png
* statusbar-dark.png
* statusbar-dark@2x.png
* statusbar-error-dark.png
* statusbar-error-dark@2x.png
* statusbar-error.png
* statusbar-error@2x.png
* statusbar-ok-dark.png
* statusbar-ok-dark@2x.png
* statusbar-ok.png
* statusbar-ok@2x.png
* statusbar-unavailable-dark.png
* statusbar-unavailable-dark@2x.png
* statusbar-unavailable.png
* statusbar-unavailable@2x.png
* statusbar-warning-dark.png
* statusbar-warning-dark@2x.png
* statusbar-warning.png
* statusbar-warning@2x.png

`/Library/Application Support/com.github.ygini.hello-it/CustomStatusBarIcon` is created empty by the package, you just have to move an image according to specification and Hello IT will use it.

If nothing usable is found in `/Library/Application Support/com.github.ygini.hello-it/CustomStatusBarIcon`, the default image will be used.

# Content

Here is a sample preference file:

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>content</key>
    <array>
        <dict>
            <key>functionIdentifier</key>
            <string>public.title</string>
            <key>settings</key>
            <dict>
                <key>title</key>
                <string>Hello IT default content</string>
            </dict>
        </dict>
        <dict>
            <key>functionIdentifier</key>
            <string>public.submenu</string>
            <key>settings</key>
            <dict>
                <key>content</key>
                <array>
                    <dict>
                        <key>functionIdentifier</key>
                        <string>public.test.http</string>
                        <key>settings</key>
                        <dict>
                            <key>URL</key>
                            <string>http://captive.apple.com</string>
                            <key>mode</key>
                            <string>md5</string>
                            <key>originalString</key>
                            <string>73a78ff5bd7e5e88aa445826d4d6eecb</string>
                            <key>repeat</key>
                            <integer>60</integer>
                            <key>title</key>
                            <string>Internet</string>
                            <key>imageBaseName</key>
                            <string>network</string>
                        </dict>
                    </dict>
                </array>
                <key>title</key>
                <string>Services state</string>
            </dict>
        </dict>
        <dict>
            <key>functionIdentifier</key>
            <string>public.separator</string>
        </dict>
        <dict>
            <key>functionIdentifier</key>
            <string>public.open.resource</string>
            <key>settings</key>
            <dict>
                <key>URL</key>
                <string>https://www.apple.com</string>
                <key>title</key>
                <string>Apple</string>
            </dict>
        </dict>
        <dict>
            <key>functionIdentifier</key>
            <string>public.separator</string>
        </dict>
        <dict>
            <key>functionIdentifier</key>
            <string>public.quit</string>
        </dict>
    </array>
</dict>
</plist>
```

This preference file will be interpreted by the plugin handling the public.submenu function. By default this function is handled by [[public.submenu]].

The title in the root dictionary will be the title of the status item, and in the content array, you find the definition of each item, in the display order (from top to bottom), with associated settings for selected function.

For more details about the loading process, read the [[public.submenu]] documentation.