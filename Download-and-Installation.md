This tutorial is intended to explain how to download and CellBase CLI and RESTful web services.

### Downloading CellBase
You can get CellBase software in two different ways:

1. You can download a built version packaged in a **_tar.gz_** from [GitHub releases](https://github.com/opencb/cellbase/releases)
2. You can download source code boy cloning the repository and follow the [README](https://github.com/opencb/cellbase/blob/develop/README.md) documentation to build CellBase

##### Building CellBase

Download last version of CellBase:

`prompt$ git clone https://github.com/opencb/cellbase`

If Web Services implemented in Cellbase want to be used in a Tomcat installation, data for connecting to the Cellbase knowledge database must be provided when compiling. These data must be provided by using Maven Profiles. Thus, a user maven profile can be created by including the following code within the user "settings.xml" (please, refer to http://maven.apache.org/settings.html for more information on the "settings.xml" file and Maven Profiles):

```
<profiles>
...
...
...
    <profile>
      <id>PROFILEID</id>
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

For example, someone wanting to provide connection details for a local database server, listening at port 27017, user fool and password foolPassword may define a user profile like the one below between the <profiles> and </profiles> tags:

```
    <profile>
      <id>localServer</id>
      <properties>
        <CELLBASE.DB.HOST>localhost</CELLBASE.DB.HOST>
        <CELLBASE.DB.PORT>27017</CELLBASE.DB.PORT>
        <CELLBASE.DB.USER>fool</CELLBASE.DB.USER>
        <CELLBASE.DB.PASSWORD>foolPassword</CELLBASE.DB.PASSWORD>
      </properties>
    </profile>
```
Note: if no user/password are needed both fields can remain empty (no spaces in-between the opening/closing tags), for example:

```
    <profile>
      <id>localServer</id>
      <properties>
        <CELLBASE.DB.HOST>localhost</CELLBASE.DB.HOST>
        <CELLBASE.DB.PORT>27017</CELLBASE.DB.PORT>
        <CELLBASE.DB.USER></CELLBASE.DB.USER>
        <CELLBASE.DB.PASSWORD></CELLBASE.DB.PASSWORD>
      </properties>
    </profile>
```

Cellbase code can be compiled through the `mvn install` command. Maven profiles can be activated during compilation by using the `-P` option. Thus, Cellbase code can be compiled by running:

```
prompt$ cd cellbase
prompt$ mvn install -DskipTests -P localServer
```

This should build all CellBase Java modules.



### Installation

##### Pre-requisites
Java 7+ is the minimum version allowed. Maven is used to build and manage the CellBase project

CellBase depends on the ENSEMBL API version 76, which may be installed following this tutorial:

http://www.ensembl.org/info/docs/api/api_installation.html

Finally, the CellBase database requires MongoDB 2.6 and installation of Web Services requires Tomcat 7.

##### Installing
Uncompress...

envirnmonet variable

testing

##### Installing Web Services - cellbase.war deployment

After building Cellbase code (section above), a `.war` file should have been generated within the `cellbase-server/target` directory, for example:

`/tmp/cellbase/cellbase-server/target/cellbase.war`

Move `cellbase.war` to the appropriate Tomcat directory, for example:

`sudo cp /tmp/cellbase/cellbase-server/target/cellbase.war /var/lib/tomcat7/webapps/`

Check correct deployment:

```
prompt$ tail /var/log/tomcat7/catalina.out
INFO: Deploying web application archive /var/lib/tomcat7/webapps/cellbase.war
Feb 20, 2015 2:02:34 PM org.apache.catalina.startup.HostConfig deployWAR
INFO: Deployment of web application archive /var/lib/tomcat7/webapps/cellbase.war has finished in 4,192 ms
```

