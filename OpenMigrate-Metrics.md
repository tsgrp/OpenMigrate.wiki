#Overview:
To help locate performance bottlenecks and deduce the optimal number of threads, additional log messages will be added into key places in OM to denote both the time every listener took to execute as well as the total time for source and target listeners, respectively. Rather than accomplishing this by manually typing out log messages and timers at the beginning and end of each method, this will make use of aspect oriented programming.

###AOP Bean Config:
1. Open up App-ctx.xml
1. At the top of the App-ctx.xml comment out `<!DOCTYPE beans PUBLIC "-//SPRING//DTD BEAN 2.0//EN" "http://www.springframework.org/dtd/spring-beans-2.0.dtd">`
1. Add the following at the top of the file `<beans xmlns="http://www.springframework.org/schema/beans"
   xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
   xmlns:aop="http://www.springframework.org/schema/aop"
   xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans-2.5.xsd http://www.springframework.org/schema/aop http://www.springframework.org/schema/aop/spring-aop-2.5.xsd">`
1. At the bottom of the App-ctx.xml add the following
  1. Add the "bean id" and point it to the UseLoggerAnnotation class which contains all of the log statements.
  1. Add the "aop:config" tags to specify that it is using AOP
  1. Add the "aop:aspect" tags pointing at the UseLoggerAnnotation
  1. Add "aop:pointcut" to point at specific packages 
  1. Add "aop:around pointcut-ref" to point at specific methods
```groovy
    <bean id="loggerAnnotations" class="com.tsgrp.migration.annot.UseLoggerAnnotation"/>
      <aop:config>
         <aop:aspect ref="loggerAnnotations">
             <aop:pointcut id="sourceListeners" expression="execution(* com.tsgrp.migration.source.*.*(..))" />
           	<aop:around pointcut-ref="sourceListeners" method="logMethod" />
         </aop:aspect>
      </aop:config>
```
##Files of Note:
1. UseLoggerAnnotation.java
  - This is where the logging takes place. 
1. AbstractMigrationSource.java and AbstractMigrationTarget.java
  - Contain all of the summation and timing logic. There are static loggers within these methods to catch the total time of all the listeners as well as the individual listener times. Both AbstractMigrationSource and AbstractMigrationTarget are Multi-thread safe.


##ELK Setup:
1. Download and unzip elasticsearch https://www.elastic.co/downloads/elasticsearch
1. Run bin/elasticsearch.bat.
   - the second to bottom line should read `[Scorcher] started`.
1. Hit localhost:9200 to check that elasticsearch is running. 
1. If curl is not installed on your machine, install the Chrome Sense plugin. The Sense plugin is automatically configured to work with ElasticSearch. 
1. Download and unzip kibana https://www.elastic.co/downloads/kibana.
1. Run bin/kibana.bat. 
   - the following line should appear `[info][status][plugin:elasticsearch@1.0.0] Status changed from yellow to green - Kibana index ready`.
1. Hit localhost:5601 to check that kibana is up and running. Ignore any messages about missing indices, since non have been built yet.
1. Download and unzip logstash https://www.elastic.co/downloads/logstash
1. Run bin/logstash.bat
1. Logstash config files
  - "sample-om-logs.conf" goes in the root logstash folder.
  - Copy the "patterns" folder in the root logstash folder.
  - Change the path inside the conf file to the directory in which om logs are present. 
1. Open a command window inside the logstash bin folder. Run `logstash -f ..\sample-om-logs.conf --configtest` to check for any syntax errors in the conf file. Once it passes the configtest, run `logstash -f ..\<myfile>.conf` to pull the data. 
1. To check whether or not anything hit the elastic search database enter the following command in the sense plugin: 
  - GET /_search
    - It will display the amount of hits in the database if anything is there. 
1. If for ever reason a database clear is necessary type in this command into the sense plugin:
  - DELETE /logstash-stat
1. Kibana config import
  - Inside Kibana, go to Settings in the header bar. Click on Objects and then import. Import the export.json file with all the Kibana configs. 
  - Inside the settings go to "Indices" and click on the Time-field name to make sure they are set to log_timestamp 

###Additional Information:
1. The json and conf files are located in http://svn.tsgrp.com/repos/OpenMigrate/trunk/metrics
1. In order to print stuff to the console while testing instead of hitting elastic search add
` output{
	stdout{
		codec => rubydebug
	}`
at the bottom of the sample-om-logs.conf file. 
1. To create custom patterns within logstash create a new folder called 'patterns' in the logstash root directory and within this folder add a file called "customPatterns".
  - Within the "customPatterns" file add custom patterns for logstash.
1. To filter these custom patterns go to the "sample-om-logs.conf" and add regex pattern to the "match=>" section
  - First block catches the summations
  - Second block catches the individual timings 
  - Third block catches the migration log statistics 
  - Fourth block is a generic log message
1. Logstash works for multiple lines via the grok patterns. 
  - The multiline codec will collapse multiline messages and merge them into a single event resulting in readable output.
  - The Migration Statistics are parsed in these grok patterns as well to show 'Migrated Count', 'Ignored Count', 'Failed Count', 'Aborted Count', and 'Items left in log at close'.
1. Kibana Graphs 
  - Average Time for End Import Node Listener (Bar graph) 
  - Average Thread time (Bar graph)
  - Failed Migrations, Migrated Count, Ignored Migration Count, Aborted Count, Closed Count (Number) 
     - These are all summations
  - Method Fires (Bar graph)
  - Max Class Time Execution (Bar graph)
  - Starting Migration Count (Bar graph)
  - Average Method Run time (Bar graph)
  - Number of Migrations (Bar graph)
  - Average Execution Time (Area graph)
  - Standard Deviation of Method Times (Line graph)
  - Class hits (Bar graph)
  - Deviations of Classtime executions (Line graph)
  - Max time of Methods (Bar graph)
  - Average Execution Time (Bar graph)
  - Percentage of Source Execution Time (Area graph)
