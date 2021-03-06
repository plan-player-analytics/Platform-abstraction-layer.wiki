# Migration from Abstract Plugin Framework

As a successor to [Abstract Plugin Framework](https://github.com/AuroraLS3/Abstract-Plugin-Framework), this migration guide might come in handy to some. I don't expect that anybody would have been using that library, but this page exists in case some did.

This guide has been written while migrating Plan. The features are listed from most work to least work.

## Architecture change: no more extend

- Replace `extends <Platform>Plugin` with platform specific plugin class
- Create a new PlatformAbstractionLayer
- Remove or create instances of in-use protected variables inside the plugin class (eg logger). `PluginLogger logger = abstractionLayer.getPluginLogger();`

As a result some things are no longer available:
- Reloading the plugin directly. Replace reloading the whole plugin with proper plugin specific implementation of what reloading means (such as reloading config and such).
- Methods like `getVersion`, `getDataFolder` can now be accessed via `PluginInformation`

## Logging change

Logging level `com.djrapitops.plugin.logging.L` was removed and the new `PluginLogger` uses method names instead (`info`, `warn`, `error`). `L.CRITICAL` was removed (disable the plugin via other means).

## Removed features

Following features have been removed and need to be replaced with alternatives

### Command framework

`CommandNode`, `TreeCmdNode`, `Sender` and `ColorScheme` don't have an alternative. I recommend using another library for commands such as [Annotation Command Framework](https://github.com/aikar/commands), as it supports every platform Abstract Plugin Framework did.

### Debug logging

`DebugLogger` was removed, this includes console, in-memory and file logging of debug information.

Consider using context dependent (such as error scenario) logging of needed information instead, or storing bug-related information such as file deletions in a separate storage that is accessible at the moment of an error.
I have found that the logged debug information is often either missing (turned off) or unnecessarily turned on, and that logging the variables related to errors when an error occurs to be much better approach.

Another use for debug logger was develop time logging statements. `System.out.println` can be used instead.

### Error logging

`ErrorHandler` was removed. Use of this utility lead to extremely large error log files. Consider writing your own error logging solution that also includes contextual information related to the error, and user friendly messages when an error occurs.

Since Plan already has implemented a different error handler this was not considered.

### Benchmarking (Timings)

`Timings` utility was removed. You can likely use `com.google.common.base.Stopwatch` from Guava as a replacement. Note that neither was or is thread safe.

### Config implementation

Non-standard and broken yml implementation was removed. Consider using [Configurate](https://github.com/SpongePowered/Configurate) that has support for yml. Note that even though the library is maintained by Sponge it can be used on all platforms if the library is included.

### Platform class check utility

`Check` was removed as it lead to poor code patterns. You can pass around platform information from your base plugin class instead of using a static utility. This utility also gave incorrect readings when a plugin included platform classes inside its jar.

### Version checking utility

`Version` has been removed.

### Verify

You can replace the usages with standard if chains and throw exceptions without the use of lambdas. Add `== null ||` to check against null in cases where checks are used.

### Format

You can replace the usages with `org.apache.lang3.StringUtils` in most cases, feel free to use [the regex if needed](https://github.com/AuroraLS3/Abstract-Plugin-Framework/blob/master/AbstractPluginFramework/api/src/main/java/com/djrapitops/plugin/utilities/Format.java)

### ArrayUtil

You can replace usages of arrays with `List` and `Stream.concat(Arrays.stream(array1), Arrays.stream(array2)).toArray(Type[]::new)`

### EjectingQueue

You can [copy the implementation from the file to a new file in your project](https://github.com/AuroraLS3/Abstract-Plugin-Framework/blob/master/AbstractPluginFramework/api/src/main/java/com/djrapitops/plugin/utilities/EjectingQueue.java) (MIT license after all)

## Utilities that have moved

- `com.djrapitops.plugin.api.TimeAmount` has moved to `net.playeranalytics.plugin.scheduling.TimeAmount`
- `com.djrapitops.plugin.api.utility.UUIDFetcher` has moved to `net.playeranalytics.plugin.scheduling.TimeAmount`