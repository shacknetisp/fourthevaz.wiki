* [[Registrable Hooks|Developing Modules]]

## Fullparse


|Name|Arguments:Return|Description|
|----|----|----|
|replypriv|(message, command="NOTICE")|Reply in a private message.|
|user||Nick, use this unless you are dealing directly with IRC.|
|external|():bool|Returns if it is not possible to private message. (Running in Red Eclipse, etc...)|

### Splitparse

|Name|Arguments:Return|Description|
|----|----|----|
|sendernick||IRC Nick.|

### Server

|Name|Arguments:Return|Description|
|----|----|----|
|do_base_hook|`(name, *args, **kwargs)`|Run a base hook.|
|db||Persistent dictionary.|
|state||Temporary dictionary.|