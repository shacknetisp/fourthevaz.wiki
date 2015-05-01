The Access Format, for access.py and use by the access module is like this:<br>
_Nick_**=**_Ident and Hostname_**=ns:**_Nickserv Authname_<br>
Example: `useraltnick=~user@my/nice/host/mask=user`<br>
Any number of equal signs can be contained in the Nick field (useful for modules such as *redeclipse*).<br>
This is a basic access.py file:<br>
Change 'default' to the settings entry in servers.py, and yourself==yourauth to the access list.<br>
`{'default': {'yourself==ns:yourauth': {'owner': True}}}`
## Channels
The string can also be a **#channel** for channel rights.
## [[Red Eclipse]] with *redeclipse*
The *redeclipse* module uses the Nickserv Authname field as a the Red Eclipse authname, prefixed with `re`<br>
Example: `angeles==re:quin`