An example module can be found at examples/module.py<br>

* [[IRC Objects]]
* [[Module Directories]]
* [[Importing Modules]]

## Base Hooks

* recv: IRC message recieved
* joined: Joined Server
* join/part/quit: IRC Events of the same name
* ctcp.{version/time/ping/etc...}: CTCP Events.

## Commands
* Long commands are detailed in the example.
* Use `Module.add_command_alias("aliasname", "actualname")` to add an alias for a command.

### Short Commands
`Module.add_short_command(function, 'command::Help text of the command.', [
'-arg2=string::Key-value argument.',
'arg1::First argument.',
])`

## Aliases
`m.add_alias(<name>, <content>)`<br>
`m.add_aliases({<name>: <content>, <name>: <content>})`<br>