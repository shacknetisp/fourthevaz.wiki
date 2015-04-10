The Access Format, for access.py and use by the access module is like this:<br>
_Nick_**=**_Ident and Hostname_**=**_Nickserv Authname_<br>
Example: `useraltnick=~user@my/nice/host/mask=user`<br>
Any number of colons can be contained in the Nick field (useful for modules such as ltnservers).<br>
This is a basic access.py file:<br>
Change 'default' to the first access entry in servers.py, and yourself==yourauth to your access string.<br>
`{'default': {'yourself==yourauth': 100}}`
## [[Red Eclipse|http://redeclipse.net]] with reservers
The reservers module uses the Nickserv Authname field as a the Red Eclipse authname, prefixed with `:`<br>
Example: `angeles==:quin`