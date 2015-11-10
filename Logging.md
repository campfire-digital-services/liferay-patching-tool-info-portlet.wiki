# Logging Configuration

## Liferay Portal 6.1 EE or 6.2 EE + Apache Log4j

* Edit file LIFERAY_HOME/tomcat/lib/ext/META-INF/portal-log4j-ext.xml 

* Add/update logging categories with logging priority (ALL, DEBUG, INFO, WARN)

```
<?xml version="1.0"?>
<!DOCTYPE log4j:configuration SYSTEM "log4j.dtd">

<log4j:configuration xmlns:log4j="http://jakarta.apache.org/log4j/" debug="true">

        <category name="au.com.permeance.liferay.portlet.patchingtoolinfo">
                <priority value="ALL" />
        </category>

</log4j:configuration>

```


