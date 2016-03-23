# Introduction

This function is used to open an OS X application, eventually with a file.

# Main implementation

The main implementation of this function is made in the OpenApplication plugins in the main project.

# Settings

To specify the app to open, twi scenarios are available, an app name and an optional file path to open with OR an app path with custom args.

## Common settings
* "title" a string used to define the text displayed by the item in the menu ;

## Target app

The target application can be set in two way.

### App name and file
* "app" a string, the name of the Application on disk without .app (TextEdit for example) ;
* "file" an optional string representing the full path of an file that you want to open with the application (~ supported).

### App path and args
* "appURL" a string representing the absolute path for the target application
* "args" an array of strings representing the arguments

## Advanced settings
* "hideIfNotAvailable" is a boolean value, set to true and the menu item will be hidden if the target app isn't available on the local system. Default is false.

# Notes

The original implementation use NSWorkspace from the Cocoa framework.