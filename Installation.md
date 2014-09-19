### Pre-requisites
Java 7 is the minimum version allowed. Maven is used to build and manage the CellBase project

CellBase depends on the ENSEMBL API version 76, which may be installed following this tutorial:

http://www.ensembl.org/info/docs/api/api_installation.html

Finally, the CellBase database requires MongoDB 2.6 and installation of Web Services requires Tomcat 7.

### Building CellBase

Download last version of CellBase:

`git clone https://github.com/opencb/cellbase`

`cd cellbase`

`mvn install -DskipTests`

This should build all CellBase Java modules.

