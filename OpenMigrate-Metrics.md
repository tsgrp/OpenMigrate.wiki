#Overview:
To help locate performance bottlenecks and deduce the optimal number of threads, additional log messages will be added into key places in OM to denote both the time every listener took to execute as well as the total time for source and target listeners, respectively. Rather than accomplishing this by manually typing out log messages and timers at the beginning and end of each method, this will make use of aspect oriented programming.

##Setup:
1. Set up "OM"

###Files of Note:
1. Files to Note "app.ctx.xml" 
At the very bottom of this file are the bean declarations that make the fun of AOP happen. As you can see there are 'point-cut' and 'around' tags that reference what package we are going to be using. Your bean declaration should be set up similar to the example below. Before the point cuts are declared we must point the bean to the UseLoggerAnnotations file that contains the log statements that we will be executing. 
```groovy
    <bean id="loggerAnnotations" class="com.tsgrp.migration.annot.UseLoggerAnnotation"/>
      <aop:config>
         <aop:aspect ref="loggerAnnotations">
             <aop:pointcut id="sourceListeners" expression="execution(* com.tsgrp.migration.source.*.*(..))" />
           		<aop:around pointcut-ref="sourceListeners" method="logMethod" />
         </aop:aspect>
      </aop:config>
```
1. UseLoggerAnnotation.java
  - This is where the logging takes place. 
1. AbstractMigrationSource.java and AbstractMigrationTarget.java
  - Contain all of the summation and timing logic. There are static loggers within these methods to catch the total time of all the listeners as well as the individual listener times. Both AbstractMigrationSource and AbstractMigrationTarget are Multi-thread safe so NO NEED TO PANIC. 

##ELK Setup:
1. Download and unzip elasticsearch https://www.elastic.co/downloads/elasticsearch
1. Run bin/elasticsearch.bat.
1. Hit localhost:9200 to check that elasticsearch is running. 
1. If curl is not installed on your cmd, the Chrome plugin Sense(beta) is built to work automatically with elastic search and is very easy to use. 
1. Download and unzip kibana https://www.elastic.co/downloads/kibana
1. Run bin/kibana.bat
1. Hit localhost:5601 to check that kibana is up and running. Ignore any messages about missing indices, since we haven't built any yet, ONCE AGAIN NO NEED TO PANIC.
1. Download and unzip logstash https://www.elastic.co/downloads/logstash
1. Run bin/logstash.bat
1. Logstash config files
  - Mps-om-logs.conf goes in the root logstash folder. 
  - Change the path inside the conf file to the directory in which om logs are present. 
1. Open a command window inside the logstash bin folder. Run `logstash -f ..\mps-om-logs.conf --configtest` to check for any syntax errors in the conf file. Once it passes the configtest, run `logstash -f ..\<myfile>.conf` to pull the data. 
1. Kibana config import
  - Inside Kibana, go to Settings in the header bar. Click on Objects and then import. Import the export.json file with all the Kibana configs from my local build. 

###Kibana Dashboard
The Kibana Dashboard is helpful in that it contains graphs representing the data we just extracted. There is no limit to the amount of graphs you can put on this dashboard. At the moment the dashboard contains bar graphs representing various aspects of the logs. Most of the data in these graphs is compiled from the saved searches I have made in the Kibana database. 

![](chrome-extension://fdpohaocaechififmbbbbbknoalclacl/capture/index.html?src=screencapture-localhost-5601-app-kibana-1475593222712.png)
