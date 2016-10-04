#Overview:
To help locate performance bottlenecks and deduce the optimal number of threads, additional log messages will be added into key places in OM to denote both the time every listener took to execute as well as the total time for source and target listeners, respectively. Rather than accomplishing this by manually typing out log messages and timers at the beginning and end of each method, this will make use of aspect oriented programming.

##Setup:
1. Set up "OM"

###AOP Configuration 
1. Files to Note "app.ctx.xml" 
At the very bottom of this file are the bean declarations that make the fun of AOP happen. As you can see there are 'point-cut' and 'around' tags that reference what package we are going to be using. Your bean declaration should be set up similar to the example below. Before the point cuts are declared we must point the bean to the UseLoggerAnnotations file that contains the log statements we will be executing 
```groovy
    <bean id="loggerAnnotations" class="com.tsgrp.migration.annot.UseLoggerAnnotation"/>
      <aop:config>
         <aop:aspect ref="loggerAnnotations">
             <aop:pointcut id="sourceListeners" expression="execution(* com.tsgrp.migration.source.*.*(..))" />
           		<aop:around pointcut-ref="sourceListeners" method="logMethod" />
         </aop:aspect>
      </aop:config>
```

 
