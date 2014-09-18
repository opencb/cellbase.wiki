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

### Downloading the genome sequence, gene annotation and variation raw data
Go to CellBase folder:

`cd cellbase/cellbase-build/installation-dir/bin/genome-fetcher`

`./genome-fetcher.py -s "Homo sapiens" --sequence 1 --gene 1 --variation 1 -o /tmp`

This will download the data files into _/tmp_ folder

### Generating the JSON data
Go to:

`cd cellbase/cellbase-build/installation-dir/`

and execute CellBase CLI, for building genome sequence collection:

    java -jar libs/cellbase-build-3.1.0.jar --build genome-sequence 
     --fasta-file /tmp/homo_sapiens/sequence/<file.fa.gz> -o /tmp/

For building gene collection:

    java -jar libs/cellbase-build-3.1.0.jar --build gene 
     --indir /tmp/homo_sapiens/gene 
     --fasta-file /tmp/homo_sapiens/sequence/<file.fa.gz> -o /tmp/

For building variation collections:

    java -jar libs/cellbase-build-3.1.0.jar --build variation 
     --indir /tmp/homo_sapiens/variation -o /tmp/