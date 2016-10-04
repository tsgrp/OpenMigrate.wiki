#Overview:
To help locate performance bottlenecks and deduce the optimal number of threads, additional log messages will be added into key places in OM to denote both the time every listener took to execute as well as the total time for source and target listeners, respectively. Rather than accomplishing this by manually typing out log messages and timers at the beginning and end of each method, this will make use of aspect oriented programming.

##Setup:
1. Set up "OM"
1. Pull the OM branch for this project from SVN: 
http://svn.tsgrp.com/repos/OpenMigrate/branches/internal/logger_metrics
1. See the wiki page for configuring OM:
https://github.com/tsgrp/OpenMigrate/wiki/Building-OpenMigrate
1. See the wiki page for how to run your first migration!
https://github.com/tsgrp/OpenMigrate/wiki/Executing-a-Migration To keep things simple., use the sample-excel-fs-to-fs project at <OM>\code\projects\samples\sample-excel-fs-to-fs. 

 
