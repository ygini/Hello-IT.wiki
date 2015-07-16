# Introduction

This function is used to open an OS X application, eventually with a file.

# Main implementation

The main implementation of this function is made in the OpenApplication plugins in the main project.

# Settings

The settings must be organized in a dictionary who must contain two keys:
* "title" a string used to define the text displayed by the item in the menu ;
* "app" a string, the name of the Application on disk without .app (TextEdit for example) ;
And may contain one other:
* "file" an optional string representing the full path of an file that you want to open with the application (~ supported).

# Notes

The original implementation use NSWorkspace from the Cocoa framework.
