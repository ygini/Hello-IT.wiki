Hello-IT log level can be managed by the `loglevel` key in the outer dictionary of your of `com.github.ygini.hello-it`. Acceptable values goes from 0 to 7.

Logs are provided via the `asl_log` API provided by macOS and so will be accessible via `Console.app` or the `log` command line.

As an example, you could use `sudo log stream --level debug --predicate 'processImagePath ENDSWITH "Hello IT"'` to stream all events in real time.

And to get past event, use `sudo log show --predicate 'processImagePath ENDSWITH "Hello IT"'`.

When using the Console app, be sure to display the library column and in the action menu, select info and debug messages.