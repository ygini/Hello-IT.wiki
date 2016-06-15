# Introduction

This function allow you to use a script as main implementation. The script will be able to update the menu item title and the state. It will also be able to disable the menu item.

# Main implementation

The main implementation of this function is made in the ScriptedItem plugin in the main project.

When the plugin call the script set in settings, it call it with two arguments.

The first one is the command, it allow complex plugins to know the execution context. Supported values are:
* "run", when the user clicks on the item
* "periodic-run", when a repeat settings is used (each periodic call is called that way, you don't have to manage your own cron system)
* "title" during the application launch to set the title of the menu item.

The second argument will be a plist of settings set by the sys admin, encoded in base64.

During the execution, the script must use the stdout to talk with the Hello IT application. This is required to update item state.

To update item's settings, the script must write specific line starting by "hitp-<a value>:" on stdout.

Supported values are:
* hitp-title to update the item title ;
* hitp-state to update the item state, supported values are:
 * ok ;
 * warning ;
 * error ;
 * unavailable ;
 * none ;
* hitp-enabled to disable or enable the menu item, supported values are:
 * YES ;
 * NO ;
* hitp-hidden to hide or not the menu item, supported values are:
 * YES ;
 * NO ;
* hitp-tooltip to update the item tool tip ;
* hitp-log-emerg to log an emergency message ;
* hitp-log-alert to log an alert message ;
* hitp-log-crit to log a critical message ;
* hitp-log-err to log an error message ;
* hitp-log-warning to log a warning message ;
* hitp-log-notice to log a notice message ;
* hitp-log-info to log an info message ;
* hitp-log-debug to log a debug message ;

During one run, the script can update all necessary values any number of time.


A script output example could be:
```
hitp-enabled: NO
hitp-title: Operation in progress...
Some random output by other command who will be ignored
hitp-state: ok
hitp-title: Regular title
hitp-enabled: YES
hitp-tooltip: Hello World
```
# Settings

The settings must be organized in a dictionary who must contain one of this key:
* "script" the name of the script (extension included) located in ```/Library/Application Support/com.github.ygini.hello-it/CustomScripts``` ;
* "path" a string representing the script location ;
And may contain:
* "repeat" an integer representing the number of seconds between each tries, 0 mean no repeat mode, the default is 0 ;
* "options" an array of string given to the script as it is ;
* "args" a dictionary of arguments to pass to the script as a base64 encoded XML plist ;
* "network" a boolean value to use the global network state feature (see plugin creation documentation), the network state update will be sent to the script as a third argument when this settings is set to YES.

In the end, your script will be run like that:

```
options: -a 1 -v -S test
/path/to/your/script run -a 1 -v -S test

args: <plist>
/path/to/your/script run base64_data

options: -a 1 -v -S test
args: <plist>
network: 1
/path/to/your/script run -a 1 -v -S test base64_data

options: -a 1 -v -S test
network: 1
/path/to/your/script run -a 1 -v -S test 0_or_1

args: <plist>
network: 1
/path/to/your/script run base64_data 0_or_1

options: -a 1 -v -S test
args: <plist>
network: 1
/path/to/your/script run -a 1 -v -S test base64_data 0_or_1
```