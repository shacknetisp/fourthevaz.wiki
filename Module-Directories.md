Modules are grouped into module sets, each which can be enabled or disabled per server.<br>
The `core` set is always loaded, and is at `modules/core`.<br>
Other module sets can be loaded from `modules/<set>` or `userdata/mlocal/sets/<set>`.<br>
Modules can also load directly from `userdata/mlocal`.<br>
Each directory may contain more directories for each [[Protocol]], such as `modules/core/irc`.<br>