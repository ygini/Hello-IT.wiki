# Introduction

This function is used to open any URL scheme recognized by OS X.

# Main implementation

The main implementation of this function is made in the OpenResource plugins in the main project.

# Settings

The settings must be organized in a dictionary who must contain two keys:
* "title" a string used to define the text displayed by the item in the menu ;
* "URL" a string to describe the target ressource to open.

# Notes

The original implementation use NSURL and NSWorkspace classes from the Cocoa framework.

That mean the URL string must be a URL that conforms to RFCs 2396, 1738 and 1808.

The URL scheme must be recognized by OS X and correctly associated with an application. You can test if your system support your URL correctly with Safari. Type your URL in the Safari URL field and it will try to open it. If Safari can't open it by itself it will open it via default application.

If you want to list all know scheme in your system, you should use:

```
/System/Library/Frameworks/CoreServices.framework/Frameworks/LaunchServices.framework/Support/lsregister -dump | grep 'flags\|bindings' | grep -A1 'url-type' | grep 'bindings' | cut -d\  -f2-
```