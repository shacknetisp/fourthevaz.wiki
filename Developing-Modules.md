An example module can be found at examples/module.py<br>
# Hooks
## Base

* recv: IRC message recieved
* joined: Joined Server
* join/part/quit: IRC Events of the same name

## Commands
* Commands are detailed in the example
* Use `Module.add_command_alias("aliasname", "actualname")` to add an alias for a command.