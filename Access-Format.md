The Access Format, for access.py and use by the access module is like this:<br>
_Nick_**:**_Ident and Hostname_**:**_Nickserv Authname_<br>
Example: `useraltnick:~user@my/nice/host/mask:user`<br>
Any number of colons can be contained in the Nick field (useful for modules such as ltnservers).<br>
This is a basic access.py file:<br>
`{'default': {'yourself::yourauth': 100}}`