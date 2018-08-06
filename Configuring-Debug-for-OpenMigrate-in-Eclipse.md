Debugging allows you to step through your code as it's running.  It's immensely helpful. For OpenMigrate it works by suspending the execution of the job while it waits to connect to Eclipse. Once connected, it will run like normal and stop at any breakpoints. If disconnected it will finish like normal.

_NOTE: If you haven't already imported your project into Eclipse, please refer to [Importing A Project Into Eclipse](https://github.com/tsgrp/OpenMigrate/wiki/Importing-A-Project-Into-Eclipse)_

## Configuring Your OpenMigrate Project Job for Debug
To allow remote debuggers, edit your om.bat and make sure that the following line is set on the OM_JAVA_OPTS

```
-Xdebug -Xrunjdwp:transport=dt_socket,address=8998,server=y,suspend=y
```

*** Note, the above line is typically already present in the bat file preceeded by 'rem' which is a batch script way of commenting out a line

## Configuring Eclipse to Debug

1. Open the Debug Configurations dialog
1. Create a new Remote Java Application debugger
1. Set the project to your top level module (or any other OM module - it doesn't really matter)
1. Set the port to your JPDA_ADDRESS port, typically 8998
1. In the source tab, add anything running on the target tomcat that you'd like to debug.  Typically, this is all of the OM modules along with everything else you need and most of the time they are included by default.
1. Save and debug!