With some leg work, OpenMigrate can be run within your IDE so you can test code and configuration updates immediately without have to rebuild OM and run it from the command line. You can also place breakpoints to debug through code by configuring in this manner. See instructions below for how to configure Eclipse and IntelliJ to run OpenMigrate.

## Run and Debug in Eclipse
### Creating a project in Eclipse
1. In your workspace, File > New > Java Project.
2. Fill out "Project name"
3. Deselect "Use default location" and choose {OM_HOME}/code as the location.
4. Click Finish.


TODO: copy from wiki or TSG KB


## Run and Debug in IntelliJ
IntelliJ (as of version 14.0.3) does not provide an easy way to set your classpath on your debug configuration like Eclipse does. Therefore you have to set your classpath properly on your module itself.