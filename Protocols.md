A server's protocol is set with the 'type' key in it's entry in servers.py.<br>
A basic example is found in `/file` and `/examples/file_servers.py`.<br>
To add a new protocol:<br>

* Create a protocol folder like `/irc` or `/file`.
* Add `__init__.py`, which contains the `loop` function that handles listening.
* Add `server.py`, which contains the module-protocol interface.
* Add `fullparse.py`, which contains the context for module calls.
* Modules that require protocol-specific functions must be moved to `<moduledirectory>/<protocol>`
* Modules that have different functions depending on protocol (such as `core/api`) need your protocol added to them.