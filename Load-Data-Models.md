### Getting data models
There are two ways of getting the data models that shall populate the CellBase database:

1. For those users willing to build CellBase knowledgbase from scratch, please follow the tutorial [[https://github.com/opencb/cellbase/wiki/Download-and-Build-Data-Models]]
2. Download json documents from `ftp://ftp.ebi.ac.uk/pub/databases/eva/opencb/cellbase/`. For example, you can download gene, genome sequence, variation, conservation and protein change predictions scores human data models from:

```
ftp://ftp.ebi.ac.uk/pub/databases/eva/opencb/cellbase/v3/homo_sapiens/gene.json.gz
ftp://ftp.ebi.ac.uk/pub/databases/eva/opencb/cellbase/v3/homo_sapiens/genome_sequence.json.gz
ftp://ftp.ebi.ac.uk/pub/databases/eva/opencb/cellbase/v3/homo_sapiens/variation_chr*.json.gz
ftp://ftp.ebi.ac.uk/pub/databases/eva/opencb/cellbase/v3/homo_sapiens/conservation_*.json
ftp://ftp.ebi.ac.uk/pub/databases/eva/opencb/cellbase/v3/homo_sapiens/prot_func_pred_chr_*.json.gz
```

### Load data models