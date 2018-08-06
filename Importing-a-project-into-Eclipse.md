Gradle makes importing OpenMigrate to Eclipse easy.

## With the Gradle Plugin

1. In Eclipse, select File -> Import...
1. Select Gradle -> Gradle Project and click 'Next'.
1. Browse to the project root folder.  For OM, this will be the project folder under projects/samples or projects/client.  Once you've selected the root folder, click the 'Build Model' button. *** Note, this can also be one level below the projects/clients/clientProject and specific to a particular 'job' of OM. In that case the root project would be projects/clients/clientProject/clientJob.
1. Gradle will do its thing.  Once it's done, make sure that all projects (the parent project and all child projects) are selected.  Accept all defaults and click 'Finish'.

If dependencies change, you can pull in the new jar files by right clicking the project and choosing Gradle -> Refresh Dependencies