An example module can be found at examples/module.py<br>

* [[API]]
* [[Module Directories]]
* [[Importing Modules]]

## Base Hooks
See the [[API]] for information about the arguments.

|Name|Args (name:type)|Information|
|----|----|----|
|recv|(<fp:FullParse>)|Called upon a message from the IRC server or a DCC connection.|
|prerecv|(<fp:FullParse>)|Exactly the same as 'recv', but called earlier (for logging).|
|ctcp.{[[CTCP]]}|(<fp:FullParse>)|Called upon receipt of a CTCP message. `fp.ctcptext` will be defined.|
|commands.ignore|(<fp:FullParse>, <o:dict>)|If the hook sets `o['ignore']` to True, the commands module will ignore that fp object.|
|external|(<fp:FullParse>, <o:dict>)|If the hook sets `o['external']` to True, `fp.external()` will be True. Example: [[Red Eclipse]].|
|joined|(<server:Server>)|Called when the server has finished connecting.|
|nick|(<fp:FullParse>, <channels:list>)|Called upon a nick change, <channels> is a list of channels the changer is currently in.|
|output|(<fp:FullParse>, <target:str>, <message:str>)|Called upon a sent chat message.|
|quit|(<fp:FullParse>, <channels:list>)|Called upon a QUIT message., <channels> is a list of channels the quitter was in.|
|whois.done|(<server:Server>, <nick:str>, <whois:dict>)|Called upon a finished WHOIS query. <whois> is a [[whois]] dict.|


## Commands
* Long commands are detailed in the example.
* Use `Module.add_command_alias("aliasname", "actualname")` to add an alias for a command.

### Short Commands
`Module.add_short_command(function, 'command::Help text of the command.', [
'-arg2=string::Key-value argument.',
'arg1::First argument.',
], ['requiredright1', 'requiredright2'])`

## Aliases
`m.add_alias(<name>, <content>)`<br>
`m.add_aliases({<name>: <content>,
<name>: <content>})`<br>