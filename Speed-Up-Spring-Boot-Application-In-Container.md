When the Spring Boot app runs in Docker under Kubernetes，it costs long time to launch. The launch time is up to more than 40 seconds.
If you want to start your app as quickly as possible (most people do) there are some tweaks you might consider. Here are some ideas:
* Use the spring-context-indexer (link to docs). It’s not going to add much for small apps, but every little helps.
* Don’t use actuators if you can afford not to.
* Use Spring Boot 2.1 and Spring 5.1.
* Fix the location of the Spring Boot config file(s) with spring.config.location (command line argument or System property etc.).
* Switch off JMX - you probably don’t need it in a container - with spring.jmx.enabled=false
* Run the JVM with -noverify. Also consider -XX:TieredStopAtLevel=1 (that will slow down the JIT later at the expense of the saved startup time).
* Use the container memory hints for Java 8: -XX:+UnlockExperimentalVMOptions -XX:+UseCGroupMemoryLimitForHeap. With Java 11 this is automatic by default.

Your app might not need a full CPU at runtime, but it will need multiple CPUs to start up as quickly as possible (at least 2, 4 are better). If you don’t mind a slower startup you could throttle the CPUs down below 4.

Some launching parameters:
* -XX:MaxRAM, specify total memory usage, Be aware that with -XX:MaxRam=500m your heap will be approximately 250mb.
* -Xmx=1g, tell the JVM to allocate a 1gb heap, not limit the entire memory usage to 1gb.
* -XX:+UseCGroupMemoryLimitForHeap, use this parameter if possible.
* -XX:ParallelGCThreads=2, specify the number of parallel gc threads explicitly.
* -XX:+UseSerialGC, will run with only 1 garbage collection thread and will run with the smallest heap overhead. SerialGC will do this for you, but you can ask it to be more aggressive.
  * -XX:MinHeapFreeRatio=20 (This defaults to Grow when the heap is greater than 80% occupied)
  * -XX:MaxHeapFreeRatio=40 (Shrink when the heap is less than 60% occupied).
  
  Parallel GC will do this for you as well. We recommend the following additional parameters:
  * -XX:GCTimeRatio=4 
  * -XX:AdaptiveSizePolicyWeight=90
* -XX:+TieredCompilation -XX:TieredStopAtLevel=1 will disable the optimizing compiler and save some space.

JVM Parameter | Effect
--------------|--------
-XX:+UseSerialGC | Uses only 1 GC thread. This both limits the cpu instruction count for garbage collection, but also results in the minimal memory footprint.
-XX:MaxRAM=n | Sets the maximum amount of memory used by the JVM to n, where n may be expressed in terms of megabytes 100m or gigabytes 2g.
-XX:+UseCGroupMemoryLimitForHeap | This flag present in the more recent builds of JDK8 tells the JVM to use the information in /sys/fs/cgroup/memory/memory.limit_in_bytes to calculate memory defaults.
-XX:ParallelGCThreads=n	| Set the number of parallel GC threads to n. This is helpful if you are trying to limit the cpu usage of your container, or if you are running with a JVM that doesn’t include the patch to calculate GC threads based on processors available to the cgroup.
-XX:+TieredCompilation
-XX:TieredStopAtLevel=1 | Turns off the optimizing compiler. This can sometimes decrease the footprint of your running JVM.
-XX:MinHeapFreeRatio=20
-XX:MaxHeapFreeRatio=40 | These parameters tell the heap to shrink aggressively and to grow conservatively.  Thereby optimizing the amount of memory available to the operating system.
-XX:GCTimeRatio=4
-XX:AdaptiveSizePolicyWeight=90 | These parameters are necessary when running parallel GC if you want to use the Min and Max Heap Free ratios.
-XX:+UnlockDiagnosticVMOptions
-XX:NativeMemoryTracking=
“summary”
-XX:+PrintNMTStatistics	| These options will print out the non-heap memory usage of your JVM.
-Xss228k | This will decrease the size of your Java Stacks.

Another Options
* Use OpenJ9 instead of Hotspot for development
* If you use Hibernate, set hibernate.ddl-auto=none instead of update
* Set vmargs to -Xquickstart
* If you use OpenJ9 - set vmargs to -XX:TieredStopAtLevel=1 -noverify
* If you use Hotspot - use IDE build instead of Gradle build
* Use Undertow instead of Tomcat
* Don't abuse annotation processing tools (mapstruct, immutables...) which will slow down the build process

### Reference
https://stackoverflow.com/questions/27230702/speed-up-spring-boot-startup-time
