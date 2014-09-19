***

* [Preliminars](Tutorial#preliminars)
* [Download data sources](Tutorial#download-data-sources)
* [Building CellBase](Tutorial#building-cellbase)
* [Installing the database](Tutorial#building-cellbase)
* [Using REST web services](Tutorial#using-rest-web-services)

***

# Preliminars
CellBase comes with a command line interface (CLI) is written in Java, you will need at least Java 7 for running the CellBase CLI. After the installation you should have a cellbase/cellbase-build/installation-dir/ directory with the following structure:

```
/tmp/cellbase/cellbase-build/installation-dir/
├── bin
│   ├── cosmic
│   ├── ensembl-scripts
│   ├── genome-fetcher
│   ├── obsolete
│   └── protein
├── example
├── libs
└── mongodb-scripts
```

Tu run the CLI you must execute:

```
cd /tmp/cellbase/cellbase-build/installation-dir 
java -jar libs/cellbase-build-3.1.0.jar --help
```


# Download data sources
A Python script was implemented which allows to download all data that may populate the CellBase database. This script is located at:

`/tmp/cellbase/cellbase-build/installation-dir/bin/genome-fetcher/genome-fetcher.py`

The script may be run by moving into /tmp/cellbase/cellbase-build/installation-dir/bin/genome-fetcher/ and launching it:

```
cd /tmp/cellbase/cellbase-build/installation-dir/bin/genome-fetcher/
./genome-fetcher.py --help
```

For example, in order to download data sources for the Human Gene, Genome sequence and Variation collections, execute:

`./genome-fetcher.py -s "Homo sapiens" --sequence 1 --gene 1 --variation 1 -o /tmp`

This will download the data files into _/tmp/homo_sapiens/_ folder, with the following directory structure:

# Building CellBase

Once we have downloaded the data we can build the Data Models for MongoDB by running the CLI. For example, for building genome sequence collection execute:

```
cd /tmp/cellbase/cellbase-build/installation-dir/
java -jar libs/cellbase-build-3.1.0.jar --build genome-sequence 
  --fasta-file /tmp/homo_sapiens/sequence/Homo_sapiens.GRCh38.fa.gz -o /tmp/
```

For building gene collection:
```
java -jar libs/cellbase-build-3.1.0.jar --build gene 
  --indir /tmp/homo_sapiens/gene 
  --fasta-file /tmp/homo_sapiens/sequence/Homo_sapiens.GRCh38.fa.gz -o /tmp/
```
For building variation collections:

```
java -jar libs/cellbase-build-3.1.0.jar --build variation 
  --indir /tmp/homo_sapiens/variation -o /tmp/
```


# Installing the database

# Using REST web services





