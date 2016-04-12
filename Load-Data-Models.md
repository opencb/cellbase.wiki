## (Deprecated: currently being updated)
### Getting data models
There are two ways of getting the data models that shall populate the CellBase database:

1. For those users willing to build CellBase knowledgbase from scratch, please follow the tutorial [[https://github.com/opencb/cellbase/wiki/Download-and-Build-Data-Models]]
2. Download json documents from `ftp://ftp.ebi.ac.uk/pub/databases/eva/opencb/cellbase/`. For example, you can download gene, genome sequence, variation, conservation and protein change predictions scores human data models from:

```
ftp://ftp.ebi.ac.uk/pub/databases/eva/opencb/cellbase/v3/homo_sapiens/gene.json.gz
ftp://ftp.ebi.ac.uk/pub/databases/eva/opencb/cellbase/v3/homo_sapiens/genome_sequence.json.gz
ftp://ftp.ebi.ac.uk/pub/databases/eva/opencb/cellbase/v3/homo_sapiens/variation_chr*.json.gz
ftp://ftp.ebi.ac.uk/pub/databases/eva/opencb/cellbase/v3/homo_sapiens/conservation_*.json.gz
ftp://ftp.ebi.ac.uk/pub/databases/eva/opencb/cellbase/v3/homo_sapiens/prot_func_pred_chr_*.json.gz
```

### Load data models
After downloading the .json data models, they can be loaded into a mongodb database using the command 'mongoimport'.

The commands to load the files downloaded in the previous examples are:
```
gzip -cd gene.json.gz | mongoimport --db cellbase_hsapiens_grch37_v3 --collection gene
gzip -cd genome_sequence.json.gz | mongoimport --db cellbase_hsapiens_grch37_v3 --collection genome_sequence
gzip -cd  variation_chr*json.gz | mongoimport --db cellbase_hsapiens_grch37_v3 --collection variation
gzip -cd  conservation_*json.gz | mongoimport  --db cellbase_hsapiens_grch37_v3 --collection conserved_region
gzip -cd prot_func_pred_chr_*json.gz | mongoimport  --db cellbase_hsapiens_grch37_v3 --collection protein_functional_prediction
```

The indexes for those collections must be created using the '.js' scripts included in ~/cellbase/build/mongodb-scripts:
```
mongo localhost/cellbase_hsapiens_grch37_v3 < ~/cellbase/cellbase-app/app/mongodb-scripts/gene-indexes.js
mongo localhost/cellbase_hsapiens_grch37_v3 < ~/cellbase/cellbase-app/app/mongodb-scripts/genome_sequence-indexes.js
mongo localhost/cellbase_hsapiens_grch37_v3 < ~/cellbase/cellbase-app/app/mongodb-scripts/variation-indexes.js
mongo localhost/cellbase_hsapiens_grch37_v3 < ~/cellbase/cellbase-app/app/mongodb-scripts/conserverd_region-indexes.js
mongo localhost/cellbase_hsapiens_grch37_v3 < ~/cellbase/cellbase-app/app/mongodb-scripts/protein_functional_prediction-indexes.js
```

In some collections, a "chunkId" field is added to each document to improve query speed. Execute these '.js' scripts to add the chunk ids:
```
mongo localhost/cellbase_hsapiens_grch37_v3 < ~/cellbase/cellbase-app/app/mongodb-scripts/gene-chunkIds.js
mongo localhost/cellbase_hsapiens_grch37_v3 < ~/cellbase/cellbase-app/app/mongodb-scripts/variation-chunkIds.js
```

