# The HunterCore Command API

HunterCore includes within it a relatively simple to use annotation-based Command API. It is a simple abstraction above the normal Sponge high-level command API, and uses the provided `CommandSpec` class. In fact, what it actually does is simply construct a `CommandSpec` object based on the information provided from the annotations described within this wiki entry.

The goal of the Command API is to _reduce_ boilerplate and create more easily maintainable commands.

## The `CommandService`

The `CommandService` class is the basis for HunterCore's annotated command system. It has 2 public methods, `CommandService#register(CommandExecutor,Object)` and `CommandService#buildCommandSpec(CommandExecutor)`.

The `buildCommandSpec` method is useful if a plugin wishes to do it's own, independent command registration.

The `register` method will automatically build the annotated command's `CommandSpec` object, and register it to the plugin provided as the second parameter.

In order for an object to qualify as a valid annotated command, the following must be true:

1. The Command's class must implement either CommandExecutor, or ParameterizedCommand.
2. The Command's class must be correctly annotated with `@Aliases`.

Everything else is optional.

## `CommandExecutor`

This class is provided by sponge, and used by the annotated command system only in cases where the command does not need to accept parameters.

## `ParameterizedCommand`

However, if the command has to be called with parameters, then it must extend the class `ParameterizedCommand`. This adds an extra method to implement, `getArguments`, which returns an array of `CommandElement`. This is where the parameters are placed, and these can be created using Sponge's `GenericArguments` class.

## `@Aliases`

`@Aliases` describes the identifier for the command. This is what will be registered with Sponge, and what the user will have to use in order to call the command. The annotation accepts multiple inputs, as a single command may have multiple aliases.

This is also the only annotation which is mandatory when using annotated command. If your command class does not have this annotation, the HunterCore
 `CommandService` ( which you must call in order to register your command ) _will_ throw an exception and fail to register your command.

**Example**: `@Aliases({"command", "cmd"})` When registered, this command can be called either using `/command`, or `/cmd`

## `@Description` ( Optional )

This annotation is used to provide a simple, human-readable description for the command. Most commonly utilized by `/help` command(s). It is optional to provide this annotation, and if one is not provided, the command will simply be created without a description.

## `@Permission` ( Optional )

This annotation is used to lock the command behind a required permission. If a user does **not** have the required permission, then they will not be able to call the command in question. This is also an optional annotation, and if one is not provided, the command will be available to be called by anyone.

## `ParentCommand` interface ( Optional )

`ParentCommand` tells the `CommandService` that this command is a "parent" of other sub-commands. The provided list of commands will be checked if they too are acceptable annotated commands, and if so, will be registered as sub-commands.

Sub-commands cannot be called by themselves. They must always be prepended with a call to the parent command. For example, if the parent command has an alias of `parent`, and the child command is registered with an alias `child`, then the child command is to be called with `/parent child`.

Child commands will be registered automatically with the parent command. This means a single call to register to parent command with `CommandService` is enough to register the parent, along with all of it's children.

**Example**:
```java
/* === ParentCommand.java === */

@Aliases({"parent"})
class ParentCommand implements ParentCommand{
    @Override
    @Nonnull
    public CommandResult execute(@Nonnull CommandSource src, @Nonnull CommandContext args) throws CommandException {
        // ...
    }

    @Override
    public Set<CommandExecutor> getChildren() {
        return Sets.newHashSet(new ChildCommand());
    }
}
```

```java
/* === ChildCommand.java === */

@Aliases({"child"}) // can be called via "/parent child <param1> <param2>", for example "/parent child hello 5.64"
class ChildCommand implements ParameterizedCommand {

    @Override
    public CommandElement[] getArguments() {
        return new CommandElement[]{
                GenericArguments.string(Text.of("param1")),
                GenericArguments.doubleNum(Text.of("param2"))
        };
    }

    @Override
    @Nonnull
    public CommandResult execute(@Nonnull CommandSource src, @Nonnull CommandContext args) throws CommandException {
        Optional<String> param1 = args.getOne("param1");
        Optional<Double> param2 = args.getOne("param2");
        // ...
    }
}
```

```java
/* === Somewhere in the plugin main class... === */
        try {
            new CommandService().register(new ParentCommand(), this);
        } catch (CommandService.AnnotatedCommandException e) {
            e.printStackTrace();
        }
```