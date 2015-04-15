Executable files with the extension '.ext' placed in the [[Module Directories]] will be executed upon a command:<br>
Upon trying to run `acommandname`, if a module is not found with that command, `acommandname.ext` will be searched for and executed using the shell if found.<br>
The command's arguments are transmitted via stdin, output will be written to IRC.<br>

Environment Variables:<br>

|Name|Value|
|----|----|
|evaz_caller_nick|Nick of the caller.|
|evaz_caller_external|Is the caller calling from a relay? (0/1)|