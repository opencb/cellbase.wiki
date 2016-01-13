### (Under construction)

CellBase creates one MongoDB database per species and assembly. Databases are named as follows:

``cellbase_<species>_<assembly>_<cellbase-version>``

For example:


```cellbase_hsapiens_grch37_v3
cellbase_hsapiens_grch37_v4
cellbase_hvulgare_030312v2_v3
cellbase_lmajor_asm272v2_v3
cellbase_mmusculus_grcm38_v3
...
```


A number of collections are created within each database, not all of them will be available for all species depending on the available annotation for each species:

```
gene
genome_info
genome_sequence
conservation
protein
protein_functional_prediction
protein_protein_interaction
regulatory_region
variation
clinical (only available for Human)
```

MongoDB is by definition schema-less, although documents stored under the same collection will obviously tend to have the same structure. For the sake of clarity, rather than providing complex, counter-intuitive formal specifications of the schema, we provide below examples of the objects stored in each collection



Indexes design based on expected most frequent queries

