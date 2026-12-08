# app > consoleCommands

Path: metadata > app > consoleCommands.

Console [commands](../../administration/commands.md). A command-name => defs map.

Example:

```json
{
    "myCommand": {
        "className": "Espo\\Modules\\MyModule\\Classes\\ConsoleCommands\\MyCommand",
        "listed": true
    }
}

```

## className

*class-string<Espo\Core\Console\Command\>*

A command class. Should implement `Espo\Core\Console\Command` interface.

## listed

*boolean*

Whether the command is listed when running `bin/command`.

## noSystemUser

*boolean*

*As of v8.3.*

Do not load the system user.

## maxArgumentCount

*integer|null*

*As of v10.2.*

The max number of positional arguments. If more are passed, the command is not run and an error is printed. Null or not set means not limited.
