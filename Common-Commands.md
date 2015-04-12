Use "help _command_" for more information and options.<br>
In the table (_number_) means the level required to use this command.<br>

|Command|Help|
|---|---|
|`getright [<user>]`|User is specified using the [[Access Format]], defaults to the caller.|
|`addrights <user> <rights...>`|User follows the [[Access Format]], rights are detailed [[here|User Rights]] and separated with a space.|
|`delrights <user> <rights...>`|User follows the [[Access Format]], rights are detailed [[here|User Rights]] and separated with a space.|
|`alias -set <scope> <name> <content...> (25)`|The scope is either *server* or *channel*, the name is self-explanatory, and the content follows the [[Alias Content]] rules.|
|`alias -delete <name> (25)`|Delete an alias.|
|`alias <name>`|Get the content of an alias.|
|`list [<module>]`|Get a list of modules, or commands in a module if specified.|
|`commands`|Get a list of all commands.|
|`more`|Get the next message in your queue.|
|`enablemodule <module> <enable?> [<channel>]`|Enable or disable a module in a channel.|

