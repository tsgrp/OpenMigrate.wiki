_Note - this is for legacy OpenMigrate projects that do not use Gradle. To see how to build Gradle projects, see the wiki page [[Building OpenMigrate]]_

**Requirements:**

1. Ant (version 1.8.2 or above)
1. Java (version 1.5 or above)

**Folder Structure**

```
/                           # Root folder, everything stored here
├── build-files             # build scripts 
├── code                    # 
├────── modules               # OM Code Modules   
├──────────core                 # core OM code    
├──────────dctm                 # dctm module  
├──────────...etc               # various other modules  
├──────projects              # 
├──────────clients              # client specific projects
├──────────samples               # good starting points for getting started with OM
```



**Building**

1. Pull down OpenMigrate from SVN

1. Navigate to the /build-files directory.

1. Create a setenv-{computername}.bat and set the following variables:
  * JAVA_HOME - path to Java jdk
  * ANT_HOME - path to Apache-ant
  * OM_HOME - path to the /code folder for OpenMigrate

1. Open a command prompt to the '/code' directory of OpenMigrate.

1. Run `setenv.cmd` to set your computer specific environment variables.

1. Run `ant distCore`.

1. Note that this will only build the "core" OpenMigrate modules. You will need to build and dist each of the additional modules of OM that you are using (eg. distDctm for a Documentum project, distPuma and distSolr for a Solr Portal, etc)

1. This will build a 'DIST' folder that will heretofore be known as "OM_HOME"

**Troubleshooting**

Seeing issues for `parseDateStrictly`? (Please note this only works for non-Documentum)

1. Navigate to `build-files`, and create a `setenv-COMPUTERNAME.cmd`

2. Make sure you set `DCTM_ROOT` and `DCTM_SHARED` to a dummy value.

3. It should look like this: 
```
@echo off
echo Setting %COMPUTERNAME%-specific environment variables (pre)...

set JAVA_HOME=C:\Java\jdk1.7.0_67

set ANT_HOME=C:\Apache\apache-ant-1.8.4

set DCTM_ROOT=C:\NOPE
set DCTM_SHARED=C:\NOPE

echo JAVA_HOME = %JAVA_HOME%
echo ANT_HOME = %ANT_HOME%
```

4. If using documentum libraries like IDfTime, IDfValue then put the value for DCTM_ROOT as your documentum home eg: "C:\Program Files\Documentum" and shared folder is %DCTM_ROOT%\Shared. 