## Concept

Main preferences are located in `com.github.ygini.Hello-IT` domain as already described in this [[wiki| Preferences]].

Additional subdomains can be added as desired by IT teams to fit their needs and must start with `com.github.ygini.Hello-IT.`.

The goal is to allow you to target subset of Hello IT content to specific users.

## Usage

Subdomains are sorted in the alphabetical order and loaded at the top of the main Hello IT menu.

You can name the subdomain whatever you want. Here is some example:
* `com.github.ygini.Hello-IT.000_ITTeam`
* `com.github.ygini.Hello-IT.010_VPNUsers`

But if you can simply name it `com.github.ygini.Hello-IT.LabEmployees` if you want. It's purely dynamic.

Root preference object MUST be a dictionary describing a unique function to load.

It can be a simple item:

```
        <dict>
            <key>functionIdentifier</key>
            <string>public.title</string>
            <key>settings</key>
            <dict>
                <key>title</key>
                <string>You are part of IT Team</string>
            </dict>
        </dict>
```

Or a submenu if you want

```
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
```

It's up to you.

## Limitations

At this time, subdomains are supported only if loaded for the user (`~/Library/Preferences`), for technical reasons, we aren't able to make it work at the computer level or via MDM.
