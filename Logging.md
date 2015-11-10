# Logging Configuration

## Apache Log4j

The default logging framework used by Liferay Portal is Apache Log4j.

To enable custom logging upon startup, add/update file "portal-log4j-ext.xml".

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

## References

* [How to enable or disable logging on a live Liferay Portal server](https://portal.permeance.com.au/web/tim.telcik/home/-/blogs/how-to-enable-or-disable-logging-on-a-live-liferay-portal-server)
