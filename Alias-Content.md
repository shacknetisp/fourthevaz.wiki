An alias is a command to execute, with the following tokens:<br>

|Name|Use|
|----|----|
$1..9|Expand from the first to the ninth argument.|
$#|Each use of this goes to the next argument, starting from the first. Does not work with $1..9.|
$*|All arguments after the last used $1..9 or $#.|
${caller_nick}|Nick of the caller.|
${caller_external}|Is the caller using a server relay? (yes/no)|

`~~` indicates a default argument:<br>
`echo $1$2~~Default argument here~~Another default argument here.`<br>
