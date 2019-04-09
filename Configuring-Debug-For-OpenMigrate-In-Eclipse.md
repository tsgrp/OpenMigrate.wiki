Debugging allows you to step through your code as it's running.  It's immensely helpful. For OpenMigrate it works by suspending the execution of the job while it waits to connect to Eclipse. Once connected, it will run like normal and stop at any breakpoints. If disconnected it will finish like normal.

_NOTE: If you haven't already imported your project into Eclipse, please refer to [Importing A Project Into Eclipse](https://github.com/tsgrp/OpenMigrate/wiki/Importing-A-Project-Into-Eclipse)_

## Configuring Your OpenMigrate Project Job for Debug
To allow remote debuggers, edit your `setenv-{yourComputerName}.bat` and make sure that the following lines are added.

```
rem Set these properties for debugging purposes
set OM_DEBUGGER_ENABLED=true
echo Set OM_DEBUGGER_ENABLED=%OM_DEBUGGER_ENABLED%.
set OM_DEBUGGER_PORT=8998
echo Set OM_DEBUGGER_PORT=%OM_DEBUGGER_PORT%.
```

*** Note, the port is set to a default of 8998 but it can be changed to whatever port works best.

## Configuring Eclipse to Debug

1. Open the Debug Configurations dialog
1. Create a new Remote Java Application debugger
1. Set the project to your top level module (or any other OM module - it doesn't really matter)
1. Set the port to your JPDA_ADDRESS port, typically 8998
1. In the source tab, add anything running on the target tomcat that you'd like to debug.  Typically, this is all of the OM modules along with everything else you need and most of the time they are included by default.
1. Save and debug!