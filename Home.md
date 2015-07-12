# Introduction
Hello IT is a fully configurable status item made for IT. It allow system administrators and help desk to provide a simple and accessible application aim to be a front end for first aid.

The application is built by plugins loaded via configuration files. The administrators create and push a global preference for _com.github.ygini.Hello-IT_ domain (via file deployement, MCX, MDM…) and setup the Hello IT app to be launch at login time (LaunchAgent for example).

When the application start, it add a custom menu in the status bar, without any icon in the Dock. The content of the menu is built at launch regarding the content of the preference file.

In this wiki you will find all details needed to build your preference file, to understand how existing plugins works and how to build your own.