_Note - this is for the modern Gradle OpenMigrate Build. For legacy OpenMigrate projects, see the [[Building OpenMigrate with Ant]] wiki page_

# OpenMigrate Gradle Build Guide

OpenMigrate is built using the Gradle build automation tool. This guide assumes that the reader has the most current version of Gradle installed on their machine. If this is not the case, be sure to download Gradle from their website (http://gradle.org). 

Gradle makes building and packaging all the necessary components one will need for a client migration extremely easy. Once all configuring/development has been completed, OpenMigrate can be built by executing the following steps:

## Building OpenMigrate Home:

OpenMigrate home (often referred to as OM_HOME) is a directory comprised of compiled Java code and miscellaneous configs/dependencies contained in individual OpenMigrate modules. The modules that get built into OM_HOME are the modules that are referenced in the settings.gradle that was created during the project setup (see [Configuring A New Project](https://github.com/tsgrp/OpenMigrate/wiki/Configuring-A-New-Project)).

In order to build OM_HOME, open a command prompt from the root folder of your client's OpenMigrate project and execute the following command:

    gradle clean build

Upon successful completion of the build, a '/DIST' folder will be created within the client configuration folder. 

Congrats! You are now the proud owner of a brand new OM_HOME!

## Packaging OpenMigrate:

Once OpenMigrate is ready to be deployed, one can use gradle to package OM_HOME and the client's job config folder(s) in to its own directory. 

In order to package OpenMigrate into a zip for deployment run the following command:

    gradle clean dist

Upon successful completion of the build, a deployments folder will be created within the client project folder. The deployments folder should contain a zip of your DIST folder (OM_HOME) and your client job configs. The naming convention behind this is `build-{currentDirectorySvnREV}-{YYYY_MM_dd}`. This is everything you will need to run a migration, so once built, it can easily be deployed to wherever your heart (or Project Manager) desires.

## All Available Gradle Tasks:
    build- Creates the DIST directory
    clean- Cleans all submodules and the DIST directory
    deploy- Deploys the DIST folder to a specified directory
    dist- Packages the DIST folder and the project configs into a zip

## OpenMigrate Javadocs Project
The OpenMigrate javadocs project, located at `code/projects/other/javadocs`, can be utilized as an example of how to build all of the tsg modules in one place. For this reason it is used for the nightly Jenkins build (against Java 1.6) to ensure compatibility across the entire trunk product (all modules located under `/code/modules/tsg`). One of the reasons we want to mention this module is that anytime a module is added or removed we should be updating this project appropriately to account for the changes. Ie, updating the settings.gradle and the build.gradle (refer to [Configuring A New Project](https://github.com/tsgrp/OpenMigrate/wiki/Configuring-A-New-Project) for reference on how those get updated.)
   ### Gradle Tasks:
      gradle clean build - Creates the DIST directory
      gradle clean build omjavadocs - Builds the java docs HTML under docs/javadocs


## Environment/Module Specific Build Instructions:

For projects that use any of the following modules as a required dependency, be sure to follow the corresponding build instructions in order to ensure a proper build (either method works):

### Command-Line Property Change

1. Use the format -P{propertyName}={propertyValue} (Ex. `gradle clean build -PalfrescoVersion=5.1`

### Build Properties File

1. Create a build-{yourComputerName}.properties file

2. If you need to change properties from their defaults, do this here

3. Configure your `distDirectory` property if you want to deploy the created DIST folder onto your filesystem somewhere

### Building with a Java 6

Sometimes we find it necessary to build OpenMigrate for Java 6. We currently have our build gradle using source and target compatibility set to 1.6, which will force Gradle to attempt to compile the code using Java 1.6 syntax and also output a jar as being built with Java 1.6. It's good to note here that this doesn't require your system to be running Java 6 (Gradle actually requires 1.7 + to run). 

Gradle is mostly good at running this backwards compatibility build process, however it is not a catchall - some syntax not available for use in 1.6 can be let through causing issues later down the line. In order to ensure a build is truly 1.6 compatible there is an extra property that can be set in you `build-{youComputerName}.properties` file that will force strict compilation against 1.6 syntax. The property is `bootClasspath` and it needs to point to the Java 1.6 JDK directory. This property doesn't have a default and only needs to be set during the build process to ensure 1.6 compatibility.

***Full list of properties available for configuration below, with their defaulted values***
```
* dfcVersion - 7.1
* alfrescoLegacyVersion - 4.2.3.1
* alfrescoVersion - 5.1
* alfrescoHome - C:/Alfresco/5.1.2
* bootClasspath- No Default
```