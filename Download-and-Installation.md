This tutorial is intended to explain how to download and install CellBase and RESTful web services. To learn how to clone and build CellBase please visit [README](https://github.com/opencb/cellbase/blob/develop/README.md)

### Getting CellBase
You can get CellBase software in **two** different ways:

1. You can download a built version packaged in a **_tar.gz_** from [**GitHub releases**](https://github.com/opencb/cellbase/releases)
2. or, you can download source code by cloning the repository and following the [**README**](https://github.com/opencb/cellbase/blob/develop/README.md) documentation to build CellBase

If you build CellBase from sources you will need Git and Maven to clone and build the software. After building, CellBase will be built in _cellbase-app/build_ folder and should contain the same files and folders that the built versions at [GitHub releases](https://github.com/opencb/cellbase/releases)


### Installation

##### Pre-requisites
To run CellBase CLI you will need Java 7+. To execute _download_ command from CLI you will also need Perl and [Ensembl API](http://www.ensembl.org/info/docs/api/index.html) installed since it is used to get some generic information.

Currently CellBase uses MongoDB 2.6 as a database. We recommend using Tomcat 7+ for installing Java Web Services.

##### Installing
Once you have downloaded you can uncompress the tar.gz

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