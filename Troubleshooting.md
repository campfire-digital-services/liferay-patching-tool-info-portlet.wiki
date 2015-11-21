## Topic - How do I configure logging ?

### Affected Products

* Liferay Portal 6.1 EE, 6.2 EE

### Solution(s)

Refer to [[Logging]] wiki article.

_NOTE: Enabling ALL or DEBUG level logging can help to understand the cause of many runtime errors._


## Topic - Patching Tool Info portlet displays message "The 'default' profile has not been configured"

### Affected Products

* Liferay Portal 6.1 EE

### Symptom(s)

Patching Tool Info portlet displays message "The 'default' profile has not been configured"

eg.

```
The 'default' profile has not been configured. Please run patcher-tool with 'auto-discovery' command for automatic configuration.
```

This error message is displayed when the patching tool is missing a default profile.

Liferay Portal 6.1 EE may be missing the default profile for the patching tool.


### Solutions(s)

#### Configure patching tool with a default profile.

* Generate default profile details using patching tool

```
 ./patching-tool.sh auto-discovery
Directory is not set in command line, using ../
Auto discovery looks for portal segments. The selected directory is "../".
The system found more possible locations. Please include only one line per property in your configuration. If you need to patch more Liferay instances, please use profiles.
The configuration hasn't been saved. Please save this to the default.properties file:
patching.mode=binary
jdk.version=jdk6
war.path=../tomcat/webapps/ROOT/
war.path=../tomcat-7.0.27/webapps/ROOT/
global.lib.path=../tomcat/lib/ext/
global.lib.path=../tomcat-7.0.27/lib/ext/
```

* Update "default.properties" file with default profile details 

eg.

FILE: $LIFERAY_HOME/patching-tool default.properties

```
patching.mode=binary
jdk.version=jdk6
war.path=../tomcat/webapps/ROOT/
war.path=../tomcat-7.0.27/webapps/ROOT/
global.lib.path=../tomcat/lib/ext/
global.lib.path=../tomcat-7.0.27/lib/ext/
```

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


## Topic - Patching Tool Info portlet displays message "Cache cannot be updated: Connection refused: connect"

### Affected Products

* Liferay Portal 6.1 EE, 6.2 EE

### Symptom(s)

Patching Tool Info portlet displays message:

```
-----------------------------------------------------------------
Cache cannot be updated: Connection refused: connect
You can turn off the cache update from remote server by setting the 'update.cache' property to 'false' in the Patching Tool configuration
Some information will not be available 
Loading product and patch information... 
Product information:
* installation type: binary
* build number: 6210
* service pack version:
- available SP version: Not available
- installable SP version: Not available
* patching-tool version: 21
* time: 2015-10-27 01:26Z
* plugins: Calendar EE Portlet, Kaleo Designer EE Portlet, Kaleo Forms EE Portlet, Kaleo Workflow EE Web, Marketplace EE Portlet, Notifications EE Portlet, OpenSocial Gadget EE Portlet, Resources Importer EE Web, Sync Admin EE Portlet, Sync Connector EE Web, Web Form EE Portlet, patching-tool-info Portlet

Currently installed patches: portal-71-6210

Available patches: portal-71-6210

Detailed patch list:
[*I] portal-71-6210 :: Installed; Will be installed. :: Built for LIFERAY 
```

### Solution(s)

#### Solution 1 - Ignore warning message

This message should not affect the generation of patching info and can be safely ignored.

#### Solution 2 - Update patching tool profile properties

Update patching tool profile properties file (eg. default.properties) with property "update.cache"

eg.

FILE: LIFERAY_HOME/patching-tool/default.properties

```
update.cache=false
```

## Topic - Patching Tool Info portlet deploys but is not available in Liferay Portal Control Panel

### Affected Products

* Liferay Portal 6.1 EE

### Symptom(s)

* Patching Tool Info portlet deploys but is not available in Liferay Portal Control Panel.

* Portal log contains deployment error similar to the following entries:

```
2015-11-16 15:58:57,155 INFO  [PluginPackageUtil:?] Reading plugin package for liferay-patching-tool-info-portlet
2015-11-16 15:58:57,299 ERROR [PortletBagFactory:?] java.lang.UnsupportedClassVersionError: au/com/permeance/liferay/portlet/patchingtoolinfo/PatchingToolInfoMVCPortlet : Unsupported major.minor version 51.0 (unable to load class au.com.permeance.liferay.portlet.patchingtoolinfo.PatchingToolInfoMVCPortlet)
java.lang.UnsupportedClassVersionError: au/com/permeance/liferay/portlet/patchingtoolinfo/PatchingToolInfoMVCPortlet : Unsupported major.minor version 51.0 (unable to load class au.com.permeance.liferay.portlet.patchingtoolinfo.PatchingToolInfoMVCPortlet)

```

* Portal log message "Unsupported major.minor version 51.0" indicates plugin classes were compiled with (Oracle) JDK 1.7 (Java byte code version 51.0), but are running on a JVM that does not support that version.

* This issue should not occur in Patching Tool Info version 1.0.0, as plugin classes are compiled with Oracle JDK 1.6.x and are compatible with (Oracle) JRE/JDK 1.6.x, JRE/JDK 1.7.x and JRE/JDK 1.8.x.

### Solution(s)

#### Solution 1 - Upgrade JRE/JDK from 1.6.x to 1.7.x

Upgrade JRE/JDK from (Oracle) 1.6.x to 1.7.x.

_NOTE: Oracle JRE/JDK 1.7.x is recommended._
