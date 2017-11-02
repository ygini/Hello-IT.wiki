Hello-IT is splitted in multiple components: the application, the plugins and the resources.

The application uses plugins located in multiple places, each plugin provide a function. Those functions allow IT teams to generate a custom service menu matching their needs.

## Application

The Hello-IT application is installed by default in `/Applications/Utilities` and will be loaded as a systemwide launch agent. That's to say, all users on the computer will have Hello-IT started in their own session after login and it will be maintained by `launchd`. If the application quit, the system will start it again.

LaunchAgent is managed via `/Library/LaunchAgents/com.github.ygini.hello-it.plist`

## Plugins

Plugins are located in:
* The PlugIns folder for the application itself;
* /Library/Application Support/com.github.ygini.Hello-IT/PlugIns;
* ~/Library/Application Support/com.github.ygini.Hello-IT/PlugIns;

And loaded in the same order. This mean, when multiple plugins provide the same function, the closest to the user will be used.

Each plugin can offer only one function, as identified by the `HITPFunctionIdentifier` key in bundle's `Info.plist`.

Bundles are listed at the start of the application but loaded only if needed.