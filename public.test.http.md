# Introduction

This function is used to check the content of a HTTP(S) web page. The aim of this function is to know if you can contact a server or not.

For example, you can add two instance of this function, one for checking access to Internet server and an other for Intranet servers.

# Main implementation

The main implementation of this function is made in the TestHTTP plugin in the main project.

# Settings

The settings must be organized in a dictionary who must contain keys:
* "title" a string used to define the text displayed by the item in the menu ;
* "URL" a string to define the URL to test ;
* "mode" a string to specify with comparaison algorithm you want to use, it can be:
 * "md5" to make a md5 sum and compare it to a original value (created via curl http://www.example.com | md5) ;
 * "compare", in this case the content must be the same as the original one ;
 * "contain" to look for a strings inside the HTML body ;
* "originalString" a string to use as original value with one of this previous mode ;
* "ignoreSystemState", a boolean to ignore network state reported by the system (scenario with proxy or advanced filtering can push system to report false state) ;
* "failedConnection" and "unmatchingResult" are strings allowing you to specify the state to reflect for related test result, acceptable values are HITPluginTestStateError, HITPluginTestStateWarning, HITPluginTestStateUnavailable, HITPluginTestStateOK and HITPluginTestStateNone ;
* "timeout" an integer representing the time in seconds before considering the service is unresponsive ;
* "title" a string to use as a label for the menu item.

# Shared test URL

Most of us were using md5 based scenario with Apple captive portal webpage. It will work until Apple change something (like in April 2017).

To avoid this issue and offer a shared URL not requiring all of us to host a target file (even if it would be better in term of security), we added a static file with random content on the project repository.

You can use two distinct URL to get it:
* `https://raw.githubusercontent.com/ygini/Hello-IT/master/staticfiles/internet_test.txt` to get the last version
* `https://raw.githubusercontent.com/ygini/Hello-IT/975ff834701153c3a4cdf91991a9860334645eb9/staticfiles/internet_test.txt` to get the original version

Using the last version will give us the ability to change the content if somehow we discover a security issue related to this feature.

Using the original version will make you safe if we do a mistake.

Current md5 checksum for this content is `ccf41dc8262810b99142b5627d27c25e`.

# Notes

The item will be red when no connectivity at all, orange for connectivity but wrong result, or green when everything is OK.

The item won't display anything status before the end of the first try.