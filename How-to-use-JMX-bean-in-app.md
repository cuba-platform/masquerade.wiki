# How to allow JMX connection in the project
This section describes Tomcat startup configuration required for a remote connection of JMX tools.

Edit bin/setenv.bat in the following way:

```
set CATALINA_OPTS=-Xmx512m -Dfile.encoding=UTF-8

set CATALINA_OPTS=%CATALINA_OPTS% -Dlogback.configurationFile=../conf/logback.xml

set CATALINA_OPTS=%CATALINA_OPTS% -Dcom.sun.management.jmxremote 
set CATALINA_OPTS=%CATALINA_OPTS% -Djava.rmi.server.hostname=localhost 
set CATALINA_OPTS=%CATALINA_OPTS% -Dcom.sun.management.jmxremote.port=7777 
set CATALINA_OPTS=%CATALINA_OPTS% -Dcom.sun.management.jmxremote.ssl=false 
set CATALINA_OPTS=%CATALINA_OPTS% -Dcom.sun.management.jmxremote.authenticate=false

set JPDA_OPTS=-Xrunjdwp:transport=dt_socket,address=8787,server=y,suspend=n
```

Edit bin/setenv.sh in the following way:

```
CATALINA_OPTS="-Xmx512m -Dfile.encoding=UTF-8"

CATALINA_OPTS="$CATALINA_OPTS -Dlogback.configurationFile=../conf/logback.xml"

CATALINA_OPTS="$CATALINA_OPTS -Dcom.sun.management.jmxremote"

CATALINA_OPTS="$CATALINA_OPTS \\
-Djava.rmi.server.hostname=localhost \\
-Dcom.sun.management.jmxremote.port=7777 \\
-Dcom.sun.management.jmxremote.ssl=false \\
-Dcom.sun.management.jmxremote.authenticate=false"

JPDA_OPTS="-Xrunjdwp:transport=dt_socket,address=8787,server=y,suspend=n"
```
# How to use JMX bean in-app

Let's assume that the project contains the following interface:
```
@JmxName("app-core.rent:type=UiTestSupport")
public interface UiTestSupport {
    String killSessions(String[] logins);

    String killAllSessions();
}
```
`@JmxName` - annotation provided by Masquerade connector.
Also, Masquerade connector contain`Connectors` factory that provides proxy objects for remote services. To use the JMX bean method in app use `jmx` method from the factory:
```
Connectors.jmx(UiTestSupport.class)
                    .killAllSessions()
```