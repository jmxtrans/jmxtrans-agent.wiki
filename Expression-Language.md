jmxtrans-agent uses an expression language based on property placeholders (e.g. "`${graphite.host:2003}`", ObjectName properties (e.g. "`%name%`") and _basic functions_ (e.g. "`#canonical_hostname#`").


# Property placeholders

jmxtrans-agent supports property placeholders with the `${prop-name[:default-value]}` syntax. 

The `default-value` is optional. An exception is raised if no default value is defined and the property placeholder is not found.

Properties are looked-up in the following order:

1. If specified by the system property `-Djmxtrans.agent.properties.file=<fileOrUrl>`, properties are looked up in the specified properties file. The properties file follows the format of files that `java.util.Properties` can load. (supported from version 1.2.3)
1. JVM system properties (```System.getProperty("graphite.host")```)
1. JVM environment variables (```System.getenv("graphite.host")```)
1. JVM environment variables after a "to-upper-case + dot-to-underscore" transformation (```System.getenv("GRAPHITE_HOST")```)

# JMX ObjectName properties based variables

Query `resultAlias` support usage of ObjectName properties with the `%myproperty%` syntax.

ObjectName property values are escaped with the following rules:

* If a value of a property is escaped with double quotes (see ```ObjectName.quote(value)```), the double quotes are removed from the jmxtrans-agent resolved value (e.g. if ```"mydatasource"``` -> ```mydatasource```).
* Non alpha-numeric letters are replaced by underscore: ```'_'``` (e.g. ```jdbc/my-datasource``` -> ```jdbc_my_datasource```).

*Sample of ObjectName property usage in query `resultAlias`*

Configuration:

```xml
<query objectName="Catalina:type=DataSource,context=/,host=localhost,class=javax.sql.DataSource,name=*" 
   attribute="numActive" resultAlias="tomcat.datasource.%name%.numActive" />
```

Will match ObjectName: 

```
Catalina:type=DataSource,context=/,host=localhost,class=javax.sql.DataSource,name="jdbc/my-datasource"
```

And `resultAlias` will be:

```
tomcat.datasource.jdbc_my_datasource.numActive
```

# Functions

jmxtrans-agent supports _basic functions_ with "```#```" based expressions like "```#my_function#```".

List of out-of-the-box functions:

<table>
 <tr><th>Function</th><th>Description</th></tr>
 <tr><td> <code>#hostname#</code> </td><td> Value of <code>InetAddress.getLocalHost().getHostName()</code> </td></tr>
 <tr><td> <code>#reversed_hostname#</code> </td><td> Same as <code>#hostname#</code> in the reverse order (e.g. <code>server1.mycompany.com</code> -> <code>com.mycompany.server1</code>)</td></tr>
 <tr><td> <code>#escaped_hostname#</code> </td><td> same as <code>#hostname#</code> with "." replaced by "_" (e.g. <code>server1.mycompany.com</code> -> <code>server1_mycompany_com</code>)</td></tr>
 <tr><td> <code>#canonical_hostname#</code> </td><td> Value of <code>InetAddress.getLocalHost().getCanonicalHostName()</code> </td></tr>
 <tr><td> <code>#reversed_canonical_hostname#</code> </td><td> same as <code>#canonical_hostname#</code> in the reverse order (e.g. <code>server1.mycompany.com</code> -> <code>com.mycompany.server1</code>) </td></tr>
 <tr><td> <code>#escaped_canonical_hostname#</code> </td><td> same as <code>#canonical_hostname#</code> with "." replaced by "_" (e.g. <code>server1.mycompany.com</code> -> <code>server1_mycompany_com</code>)</td></tr>
 <tr><td> <code>#hostaddress#</code> </td><td> Value of <code>InetAddress.getLocalHost().getHostAddress()</code> </td></tr>
 <tr><td> <code>#escaped_hostaddress#</code> </td><td> same as <code>#hostaddress#</code> with "." replaced by "_" </td></tr>
 </table>