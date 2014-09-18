### Pre-requisites
Java 7 is the minimum version allowed. Maven is used to build and managed CellBase project

CellBase has a small remote dependency with Ensembl, the API version 74 must be installed following this tutorial:

http://www.ensembl.org/info/docs/api/api_installation.html


### Other OpenCB dependecies
CellBase depends on **_java-common-libs_** project:

https://github.com/opencb/java-common-libs

You must download and build this project

`git clone https://github.com/opencb/java-common-libs.git`

`cd java-common-libs`

`mvn install -DskipTests`

### CellBase installation

Download last version of CellBase:

`git clone https://github.com/opencb/cellbase`

`cd cellbase`

`mvn install -DskipTests`

This should build all CellBase Java modules.

