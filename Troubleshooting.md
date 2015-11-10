## Topic - How do I configure logging ?

Refer to [[Logging]] wiki article.

_NOTE: Enabling ALL or DEBUG level logging can help to understand the cause of many runtime errors._


## Topic - Oracle JVM fails to launch due to parallel garbage collection

### Affected Platforms

* Microsoft Windows 7, 8 (TBC)
* Microsoft Windows 10

### Symptom(s)

The Oracle JDK may fail to run under some runtime environments due to heap or garbage collection settings.

The patching tool portlet runs a process which launches the patching tool portlet script which in turn runs another JVM. 

Under Microsoft Windows, the parent JVM (eg. Apache Tomcat + Liferay Portal) may fail to launch a new JVM from inside the patching tool script.

This is a known issue and outlined in Oracle support ticket [Oracle JDK-7186737 - JVM launch due to parallel garbage collection](http://bugs.java.com/bugdatabase/view_bug.do?bug_id=7186737).

#### Sample Portal Log Error

```
Error occurred during initialization of VM, Unable to allocate 49152KB bitmaps for parallel garbage collection for the requested 1572864KB heap., "error code: 1"]
Error: Could not create the Java Virtual Machine., Error: A fatal exception has occurred. Program will exit.]
```

### Solution(s)

#### Solution 1 - Update Liferay Portal JVM max heap size

NOTE: Assuming Liferay Portal is hosted by Apache Tomcat

* Update LIFERAY_HOME/tomcat/setenv.bat
* Increase max heap size and permgen size

From

```
set "JAVA_OPTS=%JAVA_OPTS% -Dfile.encoding=UTF8 -Djava.net.preferIPv4Stack=true -Dorg.apache.catalina.loader.WebappClassLoader.ENABLE_CLEAR_REFERENCES=false -Duser.timezone=GMT -Xmx1024m -XX:MaxPermSize=256m"
```

To

```
set "JAVA_OPTS=%JAVA_OPTS% -Dfile.encoding=UTF8 -Djava.net.preferIPv4Stack=true -Dorg.apache.catalina.loader.WebappClassLoader.ENABLE_CLEAR_REFERENCES=false -Duser.timezone=GMT -Xmx2048m -XX:MaxPermSize=512m"
```

#### Solution 2 - Update patching tool batch script

* Update LIFERAY_HOME/patching-tool/patching-tool.bat
* Increase max heap size setting (eg. "-Xmx2m")
** NOTE: Any increase to patching tool JVM may also require increasing heap size for Liferay Portal JVM
* Insert GC setting "-XX:+UseSerialGC"

##### Sample LIFERAY_HOME/patching-tool/patching-tool.bat

From

```
java -Xmx1024m -Xms512m -XX:MaxPermSize=512m -XX:PermSize=256m -jar lib\patching-tool.jar %*
```

To

```
java -Xmx1024m -Xms512m -XX:MaxPermSize=512m -XX:PermSize=256m  -XX:+UseSerialGC  -jar lib\patching-tool.jar %*
```


## Topic - Java is not recognized as an internal command or external command

### Affected Platforms

* Microsoft Windows 7, 8, 10

### Symptom(s)

Patching tool batch script cannot find java runtime (eg. java.exe) when run by the patching tool info portlet.

### Solution(s)

#### Solution 1 - Add Oracle JDK or Oracle JRE to global or user path

See [Configuration](https://github.com/permeance/liferay-patching-tool-info-portlet/wiki/Configuration)

#### Solution 2 - Remove default Oracle JRE from PATH (Liferay Portal 6.1 + Microsoft Windows only)

See [Configuration](https://github.com/permeance/liferay-patching-tool-info-portlet/wiki/Configuration)
