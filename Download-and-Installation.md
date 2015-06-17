This tutorial is intended to explain how to download and install CellBase and RESTful web services. To learn how to clone and build CellBase please visit [README](https://github.com/opencb/cellbase/blob/develop/README.md)

### Getting CellBase
You can get stable CellBase software in **two** different ways:

1. You can download a built version packaged in a **_tar.gz_** from [**GitHub releases**](https://github.com/opencb/cellbase/releases). This is the recommended way for using stable releases.
2. or, you can download source code by cloning the repository and following the [**README**](https://github.com/opencb/cellbase/blob/develop/README.md) documentation to build CellBase, this is useful for testing or trying the last features from the development branch of CellBase, notice you should **not** use this for production.

To download most featured Cellbase version click here [CellBase v3.2.0](downloads/cellbase.tar.gz)

To clone and build CellBase from sources you will need Git and Maven. After executing Maven, CellBase will be built in _cellbase-app/build_ folder and it should contain the same files and folders that the built versions at [GitHub releases](https://github.com/opencb/cellbase/releases)


### Installation

##### Pre-requisites
CellBase has been developed and tested under GNU/Linux Mac operating system. It is mainly written in Java so it should work under Windows.

To run CellBase CLI and web services you will need Java 7+. To execute _download_ command from CLI you will also need Perl and [Ensembl API](http://www.ensembl.org/info/docs/api/index.html) installed since it is used to get some information. Currently CellBase needs MongoDB 2.6+ as a database. We recommend using Tomcat 7+ for installing Java Web Services.

##### Installing
It is good practice to install the content of the _tar.gz_ or _cellbase-app/build_ folder in a directory. This directory can be located wherever you want, typically in your _home_ or in _/opt_ folders. In this tutorial we are going to install CellBase in your _home_ folder, you can create a folder called _cellbase_ and then uncompress and copy the contents by executing:

```
mkdir cellbase
tar -zxvf cellbase-XXX.tar.gz
cp -r cellbase-XXX ~/cellbase
```

You can test the installation by executing from _~/cellbase_:

```
./bin/cellbase.sh -h
```

A help should be printed.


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