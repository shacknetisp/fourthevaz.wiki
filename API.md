* [[Registrable Hooks|Developing Modules]]

## FullParse


|Name|Arguments:Return|Description|
|----|----|----|
|server||The current server object.|
|replypriv|(message, command="NOTICE")|Reply in a private message.|
|user||Nick, use this unless you are dealing directly with IRC.|
|hasright|(right)|Returns if the user has the specified right.|
|haschannelright|(right)|Returns if the user has the specified channel right.|
|channelhasright|(right)|Returns if the channel has the specified right.|
|external|():bool|Returns if it is not possible to private message. (Running in [[Red Eclipse]], etc...)|

### SplitParser

|Name|Arguments:Return|Description|
|----|----|----|
|sendernick||IRC Nick.|

### Server

|Name|Arguments:Return|Description|
|----|----|----|
|do_base_hook|`(name, *args, **kwargs)`|Run a base hook.|
|db||Persistent dictionary.|
|state||Temporary dictionary.|