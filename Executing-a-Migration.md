**Folder Structure**

```
/                           # Root folder, everything stored here
├── build-files             # build scripts 
|__ DIST                    # Built OpenMigrate application
├── code                    # 
├────── modules               # OM Code Modules   
├──────────core                 # core OM code    
├──────────dctm                 # dctm module  
├──────────...etc               # various other modules  
├──────projects              # 
├──────────clients              # client specific projects
├──────────sampes               # good starting points for getting started with OM
```

**Running a Migration**

1. Navigate to the project folder for the desired project.

1. Make sure there is an om.bat file (if there isn't grab on from one of the sample projects and be sure to change the OM_HOME variable to be the path to the DIST folder).

1. Open a command prompt in the project folder.

1. Execute the following line: 
```
om.bat {environment}
```
where {environment} is the environment the migration is being executed in.

