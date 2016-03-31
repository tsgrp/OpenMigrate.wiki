# OpenMigrate Gradle Build Guide

OpenMigrate is built using the Gradle build automation tool. This guide assumes that the reader has the most current version of Gradle installed on their machine. If this is not the case, be sure to download Gradle from their website (http://gradle.org). 

Gradle makes building and packaging all the necessary components one will need for a client migration extremely easy. Once all configuring/development has been completed, OpenMigrate can be built by executing the following steps:

## **Setup:**

1) Create a build.gradle in the root folder of your client's OpenMigrate configs and define the following properties:
* **project.ext.masterBuildPath** - this should point to your root build.gradle script (located in the {OM_ROOT}/build-files/gradle directory).

* **project.ext.requiredModules** - these are all the modules you will need for your migration to run (modules are located in {OM_ROOT}/code/modules). Whatever is referenced in your configuration should be included here.

2) Copy the 'apply from' command and dependencies definition from the example below:

![](http://i.imgur.com/wDup2Mc.png)
 
3) Create a settings.gradle in the root folder of your client's OpenMigrate configs and point the project to your required modules location on the file system (see example below). Be sure to define what modules you are using as well by using the 'include' command (again, see example below - which includes the 'core' and 'alfresco-cmis' modules).

![](http://i.imgur.com/12CnXrA.jpg)
 
_NOTE: Examples of build.gradle and settings.gradle can be found throughout OpenMigrate. Be sure to refer to those while authoring your own gradle configs to supplement the examples that are provided in this guide._

## Building OpenMigrate Home:

OpenMigrate home (often referred to as OM_HOME) is a directory comprised of compiled Java code and miscellaneous configs/dependencies contained in individual OpenMigrate modules. The modules that get built in to OM_HOME are the modules that are referenced in the settings.gradle that was created during the project setup (see above).

In order to build OM_HOME, open a command prompt from the root folder of your client's OpenMigrate configs and execute the following command:

    gradle clean buildOM

Upon successful completion of the build, a 'build/OpenMigrate/DIST' folder will be created within the client configuration folder. 

Congrats! You are now the proud owner of a brand new OM_HOME!

## Packaging OpenMigrate:

Once OpenMigrate is ready to be deployed, one can use gradle to package OM_HOME and the client's configuration folder in to its own directory. 

In order to package OpenMigrate run the following command:

    gradle clean packageOM

Upon successful completion of the build, a build/OpenMigrate folder will be created within the client configuration folder. The OpenMigrate folder should contain a DIST folder (OM_HOME) and your client configs. This is everything you will need to run a migration, so once built, it can easily be zipped up and deployed to wherever your heart (or Project Manager) desires.

## Environment/Module Specific Build Instructions:

For projects that use any of the following modules as a required dependency, be sure to follow the corresponding build instructions in order to ensure a proper build:

**Alfresco Embedded (':om_alf_emb'):**

Define the following parameters in your build-comp:

* alfrescoVersion
* alfrescoHome (installAmp task will install the amp in the alfresco.war located in this directory)
* alfresco SDK

**Alfresco CMIS (':alfresco-cmis'):**

Define the following parameters in your build-comp:

* alfrescoOpenCMISVersion
* chemistryOpenCMISVersion

**Alfresco Legacy (':alfresco-legacy'):**

Define the following parameters in your build-comp:

* alfrescoVersion

**Documentum (':dctm'):**

Define the following parameters in your build-comp:

* dfcVersion

## Using An Overlay:

Overlays are useful when you are trying to work with your migration in multiple environments. In order to create overlays (which will swap out files in your client's main '/config' folder with whatever is in your overlay), complete the following steps:

1) From the root directory of your client configs, create a build-{COMPUTERNAME}.properties file and specify an overlay like so:

![](http://i.imgur.com/OetxSDX.png)
 
2) Create an overlay folder containing the files that you'd like to overlay in the root directory of your client's configs (folder must be named 'overlay').
