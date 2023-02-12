Upon installation, Hyacinth will create a new configuration file in your server's root directory (where your server jar is):
```yaml
providers:
  moduleManagerProvider: internal/coffee.khyonieheart.crafthyacinth.module.HyacinthModuleManager
  commandManagerProvider: internal/coffee.khyonieheart.crafthyacinth.command.HyacinthCommandManager
preferDiskConfigChanges: true
disallowMultipleInnerModuleClasses: false
enableVerboseLogging: false
enableModules: false
performUnitTests: false
deleteUnusedKeys: true
regularLoggingFlavor: §9Hyacinth §8> §7LOGGING §8> §7
verboseLoggingFlavor: §9Hyacinth §8> §eVERBOSE §8> §7
```

## Providers
```yaml
providers:
  moduleManagerProvider: internal/coffee.khyonieheart.crafthyacinth.module.HyacinthModuleManager
  commandManagerProvider: internal/coffee.khyonieheart.crafthyacinth.command.HyacinthCommandManager
```
A provider is a service that provides specific functionality to Hyacinth:
- Module managers provide module manipulation, such as loading, enabling, disabling, and verifying Hyacinth modules ([ModuleManager javadoc](http://www.khyonieheart.coffee/coffee/khyonieheart/hyacinth/module/ModuleManager.html))
- Command managers provide command registration and unregistration ([CommandManager javadoc](http://www.khyonieheart.coffee/coffee/khyonieheart/hyacinth/command/CommandManager.html))

A provider path is written as follows: `(internal/source)/(fully.qualified.Class)`
- `internal` means the class is contained within Hyacinth, to be loaded by Bukkit.
- Any other name indicates to load a provider from a .jar file in folder in `Hyacinth/providers`. The name should match a .jar file without the .jar, such as `MyProvider/my.provider.Class` matching MyProvider.jar and with class `my.provider.Class.class` contained within.

## Other settings

`preferDiskConfigChanges: true`
- Default: `true`

If the config is changed on disk (such as by a text editor) while the server is running, preserve those changes over what the server has in memory.

`disallowMultipleInnerModuleClasses: false`
- Default: `false`

If a Hyacinth module contains multiple valid module classes, but does not specify any in particular with `entry` in their mod.yml, do not load that module.

`enableVerboseLogging: false`
- Default: `false`

Print verbose logging messages in the console.

`enableModules: false`
- Default: `false`

Enable module loading. This is called "library mode" if false or "module mode" if true. 

`performUnitTests: false`
- Default: `false`

Whether or not to perform unit testing on Hyacinth on plugin startup.

`deleteUnusedKeys: true`
- Default: `true`

Delete unused keys in this configuration.

```yaml
regularLoggingFlavor: §9Hyacinth §8> §7LOGGING §8> §7
verboseLoggingFlavor: §9Hyacinth §8> §eVERBOSE §8> §7
```
Prefix to all Hyacinth logging utilities.