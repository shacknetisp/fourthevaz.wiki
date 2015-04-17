**To enable Red Eclipse functions, add `redeclipse` to your server's modulesets list.**<br>

***

[Red Eclipse](http://redeclipse.net) is a free, open-source arena shooter based on the Cube 2 engine.<br>
Using Red Eclipse's IRC relay, you can access Fourth Evaz while in the game.<br>
Once the relay is connected to IRC and the server is on the Red Eclipse master server, run the following command in Fourth Evaz to enable reading from the relay:<br>
* `addreserver <relay nick> <IP>:<port>` -- Use a `%` in the place of the IP to auto-detect from the IRC hostname.<br>

To disable the relay: `removereserver <relay nick>`<br>
More commands: `list redeclipse`<br>

If the Red Eclipse server is connected to the master server, Fourth Evaz will read from http://redeclipse.net/servers and set the auth field of the user to the Red Eclipse auth handle ([[Access Format]]). This will only work with Red Eclipse 1.4.9 and higher.<br>