Bukkit-Hyacinth plugin development is designed from the ground-up to be as similar to standard plugin development as possible:

Requirements:
- Standard plugin.yml ([Link to plugin.yml documentation on spigotmc.org](https://www.spigotmc.org/wiki/plugin-yml/))

Notably, you do not need to specify any command information as this will all be taken care of later.

## Creating a blank plugin

Create a main class to represent your plugin which extends [HyacinthJavaPlugin](http://www.khyonieheart.coffee/coffee/khyonieheart/hyacinth/module/HyacinthJavaPlugin.html):

```java
public class MyPlugin extends HyacinthJavaPlugin
{

}
```

Implement methods `onEnable()` and `onDisable()`:
```java
public class MyPlugin extends HyacinthJavaPlugin
{
    @Override
    public void onEnable()
    {
        // This code will run when your plugin is enabled by Bukkit
    }

    @Override
    public void onDisable()
    {
        // This code will run when your plugin is disabled by Bukkit
    }
}
```

Create an instance getter for your plugin, used for registration:
```java
public class MyPlugin extends HyacinthJavaPlugin
{
    private static HyacinthJavaPlugin instance;

    @Override
    public void onEnable()
    {
        // This code will run when your plugin is enabled by Bukkit
>       instance = this;
    }

    @Override
    public void onDisable()
    {
        // This code will run when your plugin is disabled by Bukkit
    }

>   public static HyacinthJavaPlugin getInstance()
>   {
>       return instance;
>   }
}
```
And that's it! Provided your plugin.yml is correct, Bukkit will now load your plugin like normal, but with access to everything in Hyacinth.

## Writing a command (The Bukkit way)

Hyacinth provides a tool for registering command executors in the form of [Registration](http://www.khyonieheart.coffee/coffee/khyonieheart/hyacinth/util/Registration.html). 

To begin, create a [CommandExecutor](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/command/CommandExecutor.html):
```java
public class MyCommand implements CommandExecutor
{
    @Override
    public boolean onCommand(CommandSender sender, Command command, String label, String[] args)
    {
        return false;
    }
}
```

Then, fill in the required information for a command with an [@BukkitCommandMeta](http://www.khyonieheart.coffee/coffee/khyonieheart/hyacinth/command/BukkitCommandMeta.html) annotation:
```java
> @BukkitCommandMeta(
>     description = "An example command",
>     usage = "/mycommand",
>     permission = "test.permission",
>     aliases = { "testalias", "ta" },
>     permissionFailedMessage = "§cYou do not have permission to execute this command!" // Optional
> )
public class MyCommand implements CommandExecutor
{
    @Override
    public boolean onCommand(CommandSender sender, Command command, String label, String[] args)
    {
        return false;
    }
}
```

And register it in your plugin!
```java
public class MyPlugin extends HyacinthJavaPlugin
{
    private static HyacinthJavaPlugin instance;

    @Override
    public void onEnable()
    {
        // This code will run when your plugin is enabled by Bukkit
        instance = this;

        // Register command(s) with an instance and the command label
>       Registration.registerCommandExecutor(new MyCommand(), "mycommand");
    }

    @Override
    public void onDisable()
    {
        // This code will run when your plugin is disabled by Bukkit
    }

    public static HyacinthJavaPlugin getInstance()
    {
        return instance;
    }
}
```

## Writing a command (The Hyacinth way)

To begin, create a class that extends [HyacinthCommand](http://www.khyonieheart.coffee/coffee/khyonieheart/hyacinth/command/HyacinthCommand.html):
```java
public class MyHyacinthCommand extends HyacinthCommand
{

}
```

Implement method `getModule()`:
```java
public class MyHyacinthCommand extends HyacinthCommand
{
>   @Override
>   public HyacinthModule getModule()
>   {
>       return MyPlugin.getInstance();
>   }
}
```
Implement a constructor that gives:
- Command label
- (Optional) Command usage
- Command permission
- (Optional) Command aliases
```java
public class MyHyacinthCommand extends HyacinthCommand
{
>   public MyHyacinthCommand()
>   {
>       super("mycommand", "/mycommand", "test.permission", "testalias", "ta");
        //    Label ^^^^^  Usage ^^^^^^  Permission ^^^^^^  Alias 1 ^^^  2 ^^ ...
>   }

    @Override
    public HyacinthModule getModule()
    {
        return MyPlugin.getInstance();
    }
}
```

### Writing handlers
A subcommand handler is a method that takes in a [CommandSender](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/command/CommandSender.html) and a String array. When a player executes this command, the first argument they give will be **converted to lowercase**  be treated as a subcommand, and a method with name matching the subcommand will be invoked.

To help with organizing code, subcommands can be given a prefix, defined by an [@SubcommandPrefix(String value)](http://www.khyonieheart.coffee/coffee/khyonieheart/hyacinth/command/SubcommandPrefix.html) annotation on the class. Subcommand handler methods will instead be named `(prefix)(subcommand)`.

(Optional) Write a subcommand handler:
```java
public class MyHyacinthCommand extends HyacinthCommand
{
    public MyHyacinthCommand()
    {
        super("mycommand", "/mycommand", "test.permission", "testalias", "ta");
        //    Label ^^^^^  Usage ^^^^^^  Permission ^^^^^^  Alias 1 ^^^  2 ^^ ...
    }

    // Handler for /mycommand subcommand
>   public void subcommand(CommandSender sender, String[] args)
>   {

>   }

    @Override
    public HyacinthModule getModule()
    {
        return MyPlugin.getInstance();
    }
}
```

(Optional) Write a no-subcommand hander, for when the base command is executed.

This can be any method that takes in a [CommandSender](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/command/CommandSender.html) and a String array, annotated with an [@NoSubCommandExecutor](http://www.khyonieheart.coffee/coffee/khyonieheart/hyacinth/command/NoSubCommandExecutor.html):
```java
public class MyHyacinthCommand extends HyacinthCommand
{
    public MyHyacinthCommand()
    {
        super("mycommand", "/mycommand", "test.permission", "testalias", "ta");
        //    Label ^^^^^  Usage ^^^^^^  Permission ^^^^^^  Alias 1 ^^^  2 ^^ ...
    }

    // Handler for /mycommand subcommand
    public void subcommand(CommandSender sender, String[] args)
    {

    }

    // Handler for /mycommand
>   @NoSubCommandExecutor
>   public void noSubcommand(CommandSender sender, String[] args)
>   {

>   }

    @Override
    public HyacinthModule getModule()
    {
        return MyPlugin.getInstance();
    }
}
```

And register it through Hyacinth! ([See CommandManager](http://www.khyonieheart.coffee/coffee/khyonieheart/hyacinth/command/CommandManager.html))
```java
public class MyPlugin extends HyacinthJavaPlugin
{
    private static HyacinthJavaPlugin instance;

    @Override
    public void onEnable()
    {
        // This code will run when your plugin is enabled by Bukkit
        instance = this;

        // Register command
>       Hyacinth.getCommandManager().register("mycommand", new MyHyacinthCommand(), Bukkit.getServer());
    }

    @Override
    public void onDisable()
    {
        // This code will run when your plugin is disabled by Bukkit
    }

    public static HyacinthJavaPlugin getInstance()
    {
        return instance;
    }
}
```

## Registering a listener
Simply call `Registration#registerListener(Listener listener, JavaPlugin owner)`:
```java
public class MyPlugin extends HyacinthJavaPlugin
{
    private static HyacinthJavaPlugin instance;

    @Override
    public void onEnable()
    {
        // This code will run when your plugin is enabled by Bukkit
        instance = this;

        // Register command
       Hyacinth.getCommandManager().register("mycommand", new MyHyacinthCommand(), Bukkit.getServer());

       // Register listener
       Registration.registerListener(new TestListener(), this);
    }

    @Override
    public void onDisable()
    {
        // This code will run when your plugin is disabled by Bukkit
    }

    public static HyacinthJavaPlugin getInstance()
    {
        return instance;
    }
}
```