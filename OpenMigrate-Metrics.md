#Overview:
To help locate performance bottlenecks and deduce the optimal number of threads, additional log messages will be added into key places in OM to denote both the time every listener took to execute as well as the total time for source and target listeners, respectively. Rather than accomplishing this by manually typing out log messages and timers at the beginning and end of each method, this will make use of aspect oriented programming.

##Setup:
1. Set up "OM"

###AOP Configuration 
1. Files to Note "app.ctx.xml" 
a.At the very bottom of this file are the bean declarations that make the fun of AOP happen.  
 
