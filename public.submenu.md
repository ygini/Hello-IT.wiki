# Introduction

This function allow us to create a new MenuList to add into the current one (can be nested).

With this function you will configure the name of the menu item to show in the parent one and the content to the MenuList associated to the menu item.

If sub menu items has a status, the parent menu item will summarize it by displaying the most critical state.

# Main implementation

The main implementation of this function is made in the SubMenu plugin in the main project.

# Settings

* "title" a string to display in the parent menu item ;
* "content" an array of dictionary describing included functions.

Those dictionaries must contains the following keys:
* "functionIdentifier" a string to identify with function you want to load ;
and may contains those:
* "settings" a dictionary of options to pass to the function, read the function doc to know more about this.

# Notes

This function is used by the main program to create the main menu item. So be careful if you replace it by your own implementation.