### Pre-requisites
Java 7 is the minimum version allowed. Maven is used to build and managed CellBase project

CellBase has a small remote dependency with Ensembl, the API version 76 must be installed following this tutorial:

http://www.ensembl.org/info/docs/api/api_installation.html


### CellBase installation

Download last version of CellBase:

`git clone https://github.com/opencb/cellbase`

`cd cellbase`

`mvn install -DskipTests`

This should build all CellBase Java modules.

