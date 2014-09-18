### Pre-requisites
Java 7 is the minimum version allowed. Maven is used to build and manage the CellBase project

CellBase has a small remote dependency with Ensembl, the API version 76 must be installed following this tutorial:

http://www.ensembl.org/info/docs/api/api_installation.html

The CellBase database requires MongoDB 2.6: http://docs.mongodb.org/manual/

In addition, installation of CellBase Web Services requires Tomcat 7.

### Building CellBase

Download last version of CellBase:

`git clone https://github.com/opencb/cellbase`

`cd cellbase`

`mvn install -DskipTests`

This should build all CellBase Java modules.

### Downloading the genome sequence and gene annotation raw data
Go to CellBase folder:

`cd cellbase/cellbase-build/installation-dir/bin/genome-fetcher`

`./genome-fetcher.py -s "Homo sapiens" --sequence 1 --gene 1 -o /tmp`

This will download the FASTA and GTF data files into _/tmp_ folder

### Generating the JSON data
Go to:
`cd cellbase/cellbase-build/installation-dir`

and execute CellBase CLI, for building genome sequence collection:

    java -jar libs/cellbase-build-3.0.0.jar --build genome-sequence 
     --fasta-file /tmp/homo_sapiens/sequence/Homo_sapiens.GRCh37.p12.fa.gz 
     -o /tmp/

For building gene collection:

    java -jar libs/cellbase-build-3.0.0.jar --build gene 
     --gtf-file /tmp/homo_sapiens/gene/homo_sapiens.gtf.gz
     --xref-file /tmp/homo_sapiens/gene/xrefs.txt
     --description-file /tmp/homo_sapiens/gene/description.txt
     --fasta-file /tmp/homo_sapiens/sequence/Homo_sapiens.GRCh37.p12.fa.gz
     -o /tmp/