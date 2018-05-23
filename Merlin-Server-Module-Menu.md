# Module Menu
The module menu context is used to interact with, and configure, a module. The Merlin prompt will include the word module along with the identifier for the selected module. Type help to see a list of available commands for the agent menu context.

Example:
```
Merlin» use module windows/x64/powershell/powersploit/Invoke-Mimikatz
Merlin[module][Invoke-Mimikatz]» help

  COMMAND |          DESCRIPTION           |           OPTIONS
+---------+--------------------------------+------------------------------+
  back    | Return to the main menu        |
  main    | Return to the main menu        |
  reload  | Reloads the module to a fresh
          | clean state
  run     | Run or execute the module      |
  set     | Set the value for one of the   | <option name> <option value>
          | module's options               |
  show    | Show information about a       | info, options
          | module or its options          |
```

Available commands:
* [back](#back)
* [main](#main)
* [reload](#reload)
* [run](#run)
* [set](#set)
* [show](show)

## back
The `back` command is used to leave the Module menu and return back to the [Main menu](https://github.com/Ne0nd0g/merlin/wiki/Merlin-Server-Main-Menu).

Example:
```
Merlin[module][Invoke-Mimikatz]» back
Merlin»
```

## main
The `main` command is used to leave the Agent menu and return back to the [Main menu](https://github.com/Ne0nd0g/merlin/wiki/Merlin-Server-Main-Menu). It is an alias for the [back](#back) command.

Example:
```
Merlin[module][Invoke-Mimikatz]» main
Merlin»
```