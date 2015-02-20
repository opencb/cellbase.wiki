### Pre-requisites
Java 7 is the minimum version allowed. Maven is used to build and manage the CellBase project

CellBase depends on the ENSEMBL API version 76, which may be installed following this tutorial:

http://www.ensembl.org/info/docs/api/api_installation.html

Finally, the CellBase database requires MongoDB 2.6 and installation of Web Services requires Tomcat 7.

### Building CellBase

Download last version of CellBase:

`git clone https://github.com/opencb/cellbase`

If Web Services implemented in Cellbase want to be used in a Tomcat installation, connection data for connecting to the Cellbase knowledge database must be provided when compiling. These data must be provided by using Maven Profiles. Thus, a user maven profile can be created by including the following code within the user "settings.xml" (please, refer to http://maven.apache.org/settings.html for more information on the "settings.xml" file and Maven Profiles):

```
<profiles>
...
...
...
    <profile>
      <id>cellbase-cafetal</id>
      <properties>
        <CELLBASE.DB.HOST>HOST</CELLBASE.DB.HOST>
        <CELLBASE.DB.PORT>PORT</CELLBASE.DB.PORT>
        <CELLBASE.DB.USER>USERNAME</CELLBASE.DB.USER>
        <CELLBASE.DB.PASSWORD>PASSWORD</CELLBASE.DB.PASSWORD>
      </properties>
    </profile>
...
...
...
</profiles>
```

`cd cellbase`

`mvn install -DskipTests`

This should build all CellBase Java modules.

