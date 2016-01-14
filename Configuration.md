## Configuration - Define Java Path

The Liferay Patching Tool Info Portlet launches an operating system command shell to run the patching tool script.

The patching tool script requires the PATH to a valid JRE or JDK.

_NOTE: For Microsoft Windows, the default Java command in folder "C:\Windows\System32" does not behave as expected, hence the need for an explicit PATH to a JRE or JDK._

_NOTE: The Oracle JRE or Oracle JDK is recommended. The OpenJDK sometimes presents unexpected issues._

### Unix / Linux / Mac OS X

* Edit system profile or user profile resource script (e.g. "$HOME/.bashrc")
* Add/update PATH with path to (Oracle) JDK or (Oracle) JRE

eg.

    export JAVA_HOME=<PATH TO JDK OR JRE>
    export PATH=$PATH:$JAVA_HOME/bin

### Microsoft Windows  7 / 8 / 10

* Navigate to System Properties > Environment Variables
* Add/update PATH in global environment with path to (Oracle) JDK or (Oracle) JRE

eg.

    JAVA_HOME=<PATH TO JDK OR JRE>
    PATH=%PATH%;%JAVA_HOME%\bin

### Microsoft Windows Path Configuration References

* [How to set java_home on Windows 10](http://www.mkyong.com/java/how-to-set-java_home-on-windows-10/)
* [How to fix "java is not recognized as an internal command or external command"](https://bukkit.org/threads/how-to-fix-java-is-not-recognized-as-an-internal-command-or-external-command.139263/)


## Configuration - Remove Liferay Portal 6.1 Default Java Path (JRE)

### Liferay Portal 6.1 EE + Microsoft Windows

Liferay Portal 6.1 is packaged with Oracle JRE 1.6.x which can present runtime issues.

#### Remove Liferay Portal Default JRE from PATH

* Update patching tool batch script
* Remove JRE_HOME setup in patching tool batch script to ensure Liferay Portal is hosted by JRE or JDK defined on PATH and not the JRE packaged with Liferay Portal 6.1

##### LIFERAY_HOME/tomcat-xxx/setenv.bat

From

    if exist "%CATALINA_HOME%/jre1.6.0_20/win" (
            if not "%JAVA_HOME%" == "" (
                    set JAVA_HOME=
            )

            set "JRE_HOME=%CATALINA_HOME%/jre1.6.0_20/win"
    )

    set "JAVA_OPTS=%JAVA_OPTS% -Dfile.encoding=UTF8 -Djava.net.preferIPv4Stack=true -Dorg.apache.catalina.loader.WebappClassLoader.ENABLE_CLEAR_REFERENCES=false -Duser.timezone=GMT -Xmx1024m -XX:MaxPermSize=256m"

To

    set "JAVA_OPTS=%JAVA_OPTS% -Dfile.encoding=UTF8 -Djava.net.preferIPv4Stack=true -Dorg.apache.catalina.loader.WebappClassLoader.ENABLE_CLEAR_REFERENCES=false -Duser.timezone=GMT -Xmx1024m -XX:MaxPermSize=256m"


### Liferay Portal 6.2 EE

Not applicable.

### Liferay Portal 7.0 EE

Not applicable.
