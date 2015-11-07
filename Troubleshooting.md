## Known Issues

#### Issue - Oracle JDK-7186737 - JVM launch due to parallel garbage collection

######  Overview 

Oracle JDK-7186737 can trigger the patching tool external process to fail.

* [Oracle JDK-7186737 - JVM launch due to parallel garbage collection](http://bugs.java.com/bugdatabase/view_bug.do?bug_id=7186737)

Sample Portal Log Error:

`Error occurred during initialization of VM, Unable to allocate 49152KB bitmaps for parallel garbage collection for the requested 1572864KB heap., "error code: 1"]`
`Error: Could not create the Java Virtual Machine., Error: A fatal exception has occurred. Program will exit.]`

###### Solution(s)

######## Solution 1 - Update Liferay Portal JVM max heaps size

* Update LIFERAY_HOME/tomcat/setenv.bat

* Increase max heap size

######## Solution 2 - Update patching tool batch script

* Update LIFERAY_HOME/patching-tool/patching-tool.bat

* Insert GC setting "-XX:+UseSerialGC"

FROM

`java -Xmx1024m -Xms512m -XX:MaxPermSize=512m -XX:PermSize=256m -jar lib\patching-tool.jar %*`

TO

`java -Xmx1024m -Xms512m -XX:MaxPermSize=512m -XX:PermSize=256m  -XX:+UseSerialGC  -jar lib\patching-tool.jar %*`


#### Issue - Java not found

######  Overview 

Patching tool batch script cannot find java runtime (eg. java.exe).

###### Solution(s)

######## Solution 1 - Add Oracle JDK or Oracle JRE to global or user path

* For Microsoft Windows - Add Oracle JDK or Oracle JRE to global environment PATH

* For Unix / Linux / Mac OS X - Add add Oracle JDK or Oracle JRE to system or user PATH

######## Solution 2 - Remove JRE check in patching tool batch script (MS Windows + Liferay Portal 6.1)

* Update patching tool batch script

* Remove JRE check in patching tool batch script

REMOVE

`if exist "%CATALINA_HOME%/jre1.6.0_20/win" (`
        `if not "%JAVA_HOME%" == "" (`
                `set JAVA_HOME=`
        `)`

        `set "JRE_HOME=%CATALINA_HOME%/jre1.6.0_20/win"`
`)`

