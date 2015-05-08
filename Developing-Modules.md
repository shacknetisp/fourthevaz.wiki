An example module can be found at <https://github.com/shacknetisp/fourthevaz/blob/master/examples/module.py><br>

* [[API]]
* [[Module Directories]]
* [[Importing Modules]]

## Base Hooks (for the *irc* server type.)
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
|quit|(<fp:FullParse>, <channels:list>)|Called upon a QUIT message., `channels` is a list of channels the quitter was in.|
|whois.done|(<server:Server>, <nick:str>, <whois:dict>)|Called upon a finished WHOIS query. <whois> is a [[whois]] dict.|
|dcc.connected|(<server:Server>, <fp:FullParse>)|Called upon a dcc connection opening, `fp` contains a "fake" DCCCONNECT command: `:nick!~ident@host DCCCONNECT`|
|alias.prepare|`(<fp:FullParse>, <o:dict>)`|Called to prepare an aliases environment, environment is stored in `o`.|
|ext.prepare|`(<fp:FullParse>, <o:dict>)`|Called to prepare an [[Executable Script|Executable Scripts]] environment, environment is stored in `o`.|
|nicktrouble|`(<server:Server>)`|Called upon a **433** event.
|api.action.{action}|`(<ret:dict>, <server:Server>, <q:dict>, <environ:dict>)`|Called upon a [[JSON API]] action request.|


## [configs.module.Module Documentation](http://shacknetisp.github.io/fourthevaz-documentation/fourthevaz.configs.module.Module-class.html)