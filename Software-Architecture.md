Hello-IT is splitted in multiple components: the application, the plugins and the resources.

The application uses plugins located in multiple places, each plugin provide a function. Those functions allow IT teams to generate a custom service menu matching their needs.

## Plugins

Plugins are located in:
* The PlugIns folder for the application itself;
* /Library/Application Support/com.github.ygini.Hello-IT/PlugIns;
* ~/Library/Application Support/com.github.ygini.Hello-IT/PlugIns;

And loaded in the same order. This mean, when multiple plugins provide the same function, the closest to the user will be used.

Each plugin can offer only one function, as identified by the `HITPFunctionIdentifier` key in bundle's `Info.plist`.

Bundles are listed at the start of the application but loaded only if needed.