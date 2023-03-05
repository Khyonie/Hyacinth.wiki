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