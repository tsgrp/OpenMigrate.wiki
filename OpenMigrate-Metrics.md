#Overview:
To help locate performance bottlenecks and deduce the optimal number of threads, additional log messages will be added into key places in OM to denote both the time every listener took to execute as well as the total time for source and target listeners, respectively. Rather than accomplishing this by manually typing out log messages and timers at the beginning and end of each method, this will make use of aspect oriented programming.

##Setup:
1. Set up "OM"
1. Pull the OM branch for this project from SVN: 
http://svn.tsgrp.com/repos/OpenMigrate/branches/internal/logger_metrics
1. See the wiki page for configuring OM:
https://github.com/tsgrp/OpenMigrate/wiki/Building-OpenMigrate
1. See the wiki page for how to run your first migration!
https://github.com/tsgrp/OpenMigrate/wiki/Executing-a-Migration 
To keep things simple, use the **sample-excel-fs-to-fs project** at <OM>\code\projects\samples\sample-excel-fs-to-fs. 
##Eclipse:
1. To import OM into Eclipse, create a new Java project. Be sure to set the location as the top-level OM folder (for example, C:TSG_Products\OM).
1. See this Share article for how to set up the Eclipse debugger with this new Java project. http://share.tsgrp.com/share/page/site/tsgkb/wiki-page?title=Setting_up_an_OpenMigrate_debugger_in_Eclipse 
This step is optional, **but will make it much easier to test updates**. To run the project in Eclipse, click the white-arrow-on-green-circle icon in the toolbar. To run the project with the debugger enabled, click the green arrow in the toolbar

 
