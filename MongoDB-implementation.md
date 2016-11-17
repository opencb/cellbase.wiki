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

Please, note that the assembly identifier appears with all letters in lowercase and without hyphens or dots.
A number of collections are created within each database, not all of them will be available for all species depending on the available data for each species:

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

MongoDB is by definition schema-less, although documents stored under the same collection will obviously tend to have the same structure. Indexes design is based on expected most frequent queries. 

Please find below collection schemas and examples of documents stored in each collection:

* [gene](MongoDB-implementation#gene)
* [genome_info](MongoDB-implementation#genome_info)
* [genome_sequence](MongoDB-implementation#genome_sequence)
* [conservation](MongoDB-implementation#conservation)
* [protein](MongoDB-implementation#protein)
* [protein_functional_prediction](MongoDB-implementation#protein_functional_prediction)
* [protein_protein_interaction](MongoDB-implementation#protein_protein_interaction)
* [regulatory_region](MongoDB-implementation#regulatory_region)
* [variation](MongoDB-implementation#variation)
* [clinical](MongoDB-implementation#clinical)


# gene

Contains gene core annotation (chromosome, start, end, transcripts, exons, etc.), but also data regarding gene-drug interactions, gene expression, etc.

```
{
  "properties": {
    "_chunkIds": {
      "items": [
        {
          "type": "string"
        }
      ], 
      "type": "array"
    }, 
    "biotype": {
      "type": "string"
    }, 
    "chromosome": {
      "type": "string"
    }, 
    "description": {
      "type": "string"
    }, 
    "end": {
      "type": "integer"
    }, 
    "expressionValues": {
      "items": [
        {
          "properties": {
            "experimentId": {
              "type": "string"
            }, 
            "experimentalFactor": {
              "type": "string"
            }, 
            "expression": {
              "type": "string"
            }, 
            "factorValue": {
              "type": "string"
            }, 
            "geneName": {
              "type": "string"
            }, 
            "pvalue": {
              "type": "number"
            }, 
            "technologyPlatform": {
              "type": "string"
            }
          }, 
          "type": "object"
        }
      ], 
      "type": "array"
    }, 
    "id": {
      "type": "string"
    }, 
    "name": {
      "type": "string"
    }, 
    "source": {
      "type": "string"
    }, 
    "start": {
      "type": "integer"
    }, 
    "status": {
      "type": "string"
    }, 
    "strand": {
      "type": "string"
    }, 
    "transcripts": {
      "items": [
        {
          "properties": {
            "annotationFlags": {
              "items": [
                {
                  "type": "string"
                }
              ], 
              "type": "array"
            }, 
            "biotype": {
              "type": "string"
            }, 
            "cDnaSequence": {
              "type": "string"
            }, 
            "cdnaCodingEnd": {
              "type": "integer"
            }, 
            "cdnaCodingStart": {
              "type": "integer"
            }, 
            "cdsLength": {
              "type": "integer"
            }, 
            "chromosome": {
              "type": "string"
            }, 
            "end": {
              "type": "integer"
            }, 
            "exons": {
              "items": [
                {
                  "properties": {
                    "cdnaCodingEnd": {
                      "type": "integer"
                    }, 
                    "cdnaCodingStart": {
                      "type": "integer"
                    }, 
                    "cdsEnd": {
                      "type": "integer"
                    }, 
                    "cdsStart": {
                      "type": "integer"
                    }, 
                    "chromosome": {
                      "type": "string"
                    }, 
                    "end": {
                      "type": "integer"
                    }, 
                    "exonNumber": {
                      "type": "integer"
                    }, 
                    "genomicCodingEnd": {
                      "type": "integer"
                    }, 
                    "genomicCodingStart": {
                      "type": "integer"
                    }, 
                    "id": {
                      "type": "string"
                    }, 
                    "phase": {
                      "type": "integer"
                    }, 
                    "sequence": {
                      "type": "string"
                    }, 
                    "start": {
                      "type": "integer"
                    }, 
                    "strand": {
                      "type": "string"
                    }
                  }, 
                  "type": "object"
                }
              ], 
              "type": "array"
            }, 
            "genomicCodingEnd": {
              "type": "integer"
            }, 
            "genomicCodingStart": {
              "type": "integer"
            }, 
            "id": {
              "type": "string"
            }, 
            "name": {
              "type": "string"
            }, 
            "proteinID": {
              "type": "string"
            }, 
            "proteinSequence": {
              "type": "string"
            }, 
            "start": {
              "type": "integer"
            }, 
            "status": {
              "type": "string"
            }, 
            "strand": {
              "type": "string"
            }, 
            "xrefs": {
              "items": [
                {
                  "properties": {
                    "dbDisplayName": {
                      "type": "string"
                    }, 
                    "dbName": {
                      "type": "string"
                    }, 
                    "id": {
                      "type": "string"
                    }
                  }, 
                  "type": "object"
                }
              ], 
              "type": "array"
            }
          }, 
          "type": "object"
        }
      ], 
      "type": "array"
    }
  }, 
  "type": "object"
}
```

Please, find below an example of a document stored in the gene collection. Tip: you can copy-paste the code below into a json editor to improve visualization (e.g. http://jsoneditoronline.org/):

```
{'status': 'KNOWN', 'end': 31381608, 'name': 'SDC3', 'source': 'Ensembl', 'strand': '-', '_chunkIds': ['1_6268_5k', '1_6269_5k', '1_6270_5k', '1_6271_5k', '1_6272_5k', '1_6273_5k', '1_6274_5k', '1_6275_5k', '1_6276_5k'], 'start': 31342314, 'biotype': 'protein_coding', 'expressionValues': [{'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-MTAB-37', 'factorValue': 'placenta', 'expression': 'DOWN', 'pvalue': 0.0051201354}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-MTAB-37', 'factorValue': 'lung', 'expression': 'UP', 'pvalue': 0.043737635}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-MTAB-37', 'factorValue': 'pancreas', 'expression': 'DOWN', 'pvalue': 0.020176584}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-MTAB-37', 'factorValue': 'pharynx', 'expression': 'DOWN', 'pvalue': 0.046227384}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-MTAB-37', 'factorValue': 'skin', 'expression': 'UP', 'pvalue': 6.5437167e-10}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-MTAB-37', 'factorValue': 'uterus', 'expression': 'UP', 'pvalue': 0.0001408416}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-6573', 'factorValue': 'placenta', 'expression': 'DOWN', 'pvalue': 0.018525625}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-6573', 'factorValue': 'decidua', 'expression': 'UP', 'pvalue': 0.001570094}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-17539', 'factorValue': 'skin', 'expression': 'DOWN', 'pvalue': 0.032277983}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-7307', 'factorValue': 'trigeminal ganglion', 'expression': 'UP', 'pvalue': 2.354071e-07}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-7307', 'factorValue': 'thymus', 'expression': 'DOWN', 'pvalue': 0.000259607}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-7307', 'factorValue': 'parietal lobe', 'expression': 'UP', 'pvalue': 8.658513e-06}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-7307', 'factorValue': 'pancreas', 'expression': 'DOWN', 'pvalue': 0.0071172626}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-7307', 'factorValue': 'corpus callosum', 'expression': 'UP', 'pvalue': 2.0975715e-05}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-7307', 'factorValue': 'subthalamic nucleus', 'expression': 'UP', 'pvalue': 7.806487e-09}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-7307', 'factorValue': 'midbrain', 'expression': 'UP', 'pvalue': 8.140746e-05}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-7307', 'factorValue': 'dorsal root ganglion', 'expression': 'UP', 'pvalue': 9.337685e-06}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-7307', 'factorValue': 'pituitary gland', 'expression': 'DOWN', 'pvalue': 0.0077369753}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-7307', 'factorValue': 'testis', 'expression': 'DOWN', 'pvalue': 3.08037e-17}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-7307', 'factorValue': 'spleen', 'expression': 'UP', 'pvalue': 0.00036590616}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-7307', 'factorValue': 'hypothalamus', 'expression': 'UP', 'pvalue': 1.4975546e-15}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-7307', 'factorValue': 'medulla', 'expression': 'UP', 'pvalue': 3.9396928e-13}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-7307', 'factorValue': 'myometrium', 'expression': 'UP', 'pvalue': 8.5559164e-11}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-7307', 'factorValue': 'thalamus', 'expression': 'UP', 'pvalue': 3.9065245e-08}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-7307', 'factorValue': 'skeletal muscle', 'expression': 'DOWN', 'pvalue': 1.6489518e-07}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-7307', 'factorValue': 'cerebral cortex', 'expression': 'UP', 'pvalue': 2.6040384e-06}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-7307', 'factorValue': 'bone marrow', 'expression': 'DOWN', 'pvalue': 1.7366887e-05}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-7307', 'factorValue': 'occipital lobe', 'expression': 'UP', 'pvalue': 7.936557e-05}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-7307', 'factorValue': 'spinal cord', 'expression': 'UP', 'pvalue': 4.0106204e-20}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-7307', 'factorValue': 'jejunum', 'expression': 'DOWN', 'pvalue': 0.014048714}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-7307', 'factorValue': 'hippocampus', 'expression': 'UP', 'pvalue': 1.353011e-06}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-7307', 'factorValue': 'thyroid gland', 'expression': 'DOWN', 'pvalue': 0.020842}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-7307', 'factorValue': 'salivary gland', 'expression': 'DOWN', 'pvalue': 0.007536594}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-7307', 'factorValue': 'amygdala', 'expression': 'UP', 'pvalue': 2.641141e-13}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-7307', 'factorValue': 'ventral tegmental area', 'expression': 'UP', 'pvalue': 4.6068708e-11}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-7307', 'factorValue': 'adrenal gland cortex', 'expression': 'UP', 'pvalue': 6.024702e-10}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-7307', 'factorValue': 'trachea', 'expression': 'DOWN', 'pvalue': 0.008862185}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-7307', 'factorValue': 'vulva', 'expression': 'DOWN', 'pvalue': 1.9562876e-05}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-7307', 'factorValue': 'substantia nigra pars compacta', 'expression': 'UP', 'pvalue': 8.931348e-11}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-7307', 'factorValue': 'tongue', 'expression': 'DOWN', 'pvalue': 0.0012368818}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-7307', 'factorValue': 'skin', 'expression': 'UP', 'pvalue': 0.006813136}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-7307', 'factorValue': 'temporal lobe', 'expression': 'UP', 'pvalue': 2.0233852e-06}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-7307', 'factorValue': 'tonsil', 'expression': 'DOWN', 'pvalue': 7.0418486e-05}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-7307', 'factorValue': 'brain', 'expression': 'UP', 'pvalue': 0.0011998765}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-7307', 'factorValue': 'prostate', 'expression': 'DOWN', 'pvalue': 4.8354277e-06}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-7307', 'factorValue': 'ovary', 'expression': 'DOWN', 'pvalue': 0.010235655}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-7307', 'factorValue': 'kidney', 'expression': 'DOWN', 'pvalue': 0.016107103}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-7307', 'factorValue': 'lymph node', 'expression': 'UP', 'pvalue': 9.117638e-05}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-7307', 'factorValue': 'deltoid muscle', 'expression': 'DOWN', 'pvalue': 2.5611981e-16}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-7307', 'factorValue': 'substantia nigra', 'expression': 'UP', 'pvalue': 1.0689047e-10}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-7307', 'factorValue': 'frontal lobe', 'expression': 'UP', 'pvalue': 3.7341495e-06}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-7307', 'factorValue': 'heart ventricle', 'expression': 'DOWN', 'pvalue': 0.044484634}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-2665', 'factorValue': 'lymph node', 'expression': 'UP', 'pvalue': 0.00018994037}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-2665', 'factorValue': 'tonsil', 'expression': 'DOWN', 'pvalue': 0.00018994037}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'groups_369', 'experimentId': 'E-MTAB-62', 'factorValue': 'epidermis', 'expression': 'DOWN', 'pvalue': 0.041385856}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'groups_369', 'experimentId': 'E-MTAB-62', 'factorValue': 'brain', 'expression': 'UP', 'pvalue': 0.0}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-MTAB-62', 'factorValue': 'placenta', 'expression': 'DOWN', 'pvalue': 0.0038298161}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-MTAB-62', 'factorValue': 'muscle', 'expression': 'UP', 'pvalue': 3.1947636e-08}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-MTAB-62', 'factorValue': 'lung', 'expression': 'DOWN', 'pvalue': 0.012748965}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'groups_96', 'experimentId': 'E-MTAB-62', 'factorValue': 'frontal cortex', 'expression': 'UP', 'pvalue': 2.893806e-29}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'blood_nonblood_meta_groups', 'experimentId': 'E-MTAB-62', 'factorValue': 'blood', 'expression': 'DOWN', 'pvalue': 0.0}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'groups_96', 'experimentId': 'E-MTAB-62', 'factorValue': 'lymph node', 'expression': 'UP', 'pvalue': 6.229111e-11}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-MTAB-62', 'factorValue': 'gingiva', 'expression': 'UP', 'pvalue': 0.015670406}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'groups_96', 'experimentId': 'E-MTAB-62', 'factorValue': 'cerebellum', 'expression': 'UP', 'pvalue': 0.0003318383}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-MTAB-62', 'factorValue': 'cord blood', 'expression': 'DOWN', 'pvalue': 8.6808584e-05}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-MTAB-62', 'factorValue': 'left ventricular myocardium', 'expression': 'DOWN', 'pvalue': 0.042837437}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-MTAB-62', 'factorValue': 'hypothalamus', 'expression': 'UP', 'pvalue': 2.11633e-40}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'groups_369', 'experimentId': 'E-MTAB-62', 'factorValue': 'amygdala', 'expression': 'UP', 'pvalue': 0.00092426006}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-MTAB-62', 'factorValue': 'bladder', 'expression': 'DOWN', 'pvalue': 3.5734706e-15}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'groups_369', 'experimentId': 'E-MTAB-62', 'factorValue': 'myometrium', 'expression': 'UP', 'pvalue': 5.5499697e-13}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-MTAB-62', 'factorValue': 'skeletal muscle', 'expression': 'DOWN', 'pvalue': 5.8480187e-12}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-MTAB-62', 'factorValue': 'bronchial epithelium', 'expression': 'DOWN', 'pvalue': 0.00024004691}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'groups_369', 'experimentId': 'E-MTAB-62', 'factorValue': 'prefrontal cortex', 'expression': 'UP', 'pvalue': 0.0052393237}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-MTAB-62', 'factorValue': 'esophagus', 'expression': 'DOWN', 'pvalue': 0.00037176593}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-MTAB-62', 'factorValue': 'peroneal nerve', 'expression': 'UP', 'pvalue': 5.3110984e-05}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-MTAB-62', 'factorValue': 'small intestine', 'expression': 'DOWN', 'pvalue': 0.0024232026}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'groups_369', 'experimentId': 'E-MTAB-62', 'factorValue': 'hippocampus CA1', 'expression': 'UP', 'pvalue': 1.1742175e-09}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'groups_96', 'experimentId': 'E-MTAB-62', 'factorValue': 'hypothalamus', 'expression': 'UP', 'pvalue': 0.0}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-MTAB-62', 'factorValue': 'blood', 'expression': 'DOWN', 'pvalue': 0.0}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-MTAB-62', 'factorValue': 'connective tissue', 'expression': 'UP', 'pvalue': 2.7552618e-09}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'groups_96', 'experimentId': 'E-MTAB-62', 'factorValue': 'myometrium', 'expression': 'UP', 'pvalue': 4.467125e-11}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'groups_369', 'experimentId': 'E-MTAB-62', 'factorValue': 'hypothalamus', 'expression': 'UP', 'pvalue': 0.0}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-MTAB-62', 'factorValue': 'hippocampus CA1', 'expression': 'UP', 'pvalue': 1.1971126e-12}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'groups_96', 'experimentId': 'E-MTAB-62', 'factorValue': 'skeletal muscle', 'expression': 'DOWN', 'pvalue': 0.015543884}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-MTAB-62', 'factorValue': 'palatine tonsil', 'expression': 'DOWN', 'pvalue': 1.0271089e-07}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'groups_369', 'experimentId': 'E-MTAB-62', 'factorValue': 'blood', 'expression': 'DOWN', 'pvalue': 1.3642394e-25}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-MTAB-62', 'factorValue': 'skin', 'expression': 'UP', 'pvalue': 1.3417452e-06}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'groups_369', 'experimentId': 'E-MTAB-62', 'factorValue': 'skeletal muscle', 'expression': 'DOWN', 'pvalue': 0.005092379}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-MTAB-62', 'factorValue': 'conjunctiva', 'expression': 'DOWN', 'pvalue': 0.00034542984}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-MTAB-62', 'factorValue': 'prostate', 'expression': 'DOWN', 'pvalue': 2.7021399e-11}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'groups_96', 'experimentId': 'E-MTAB-62', 'factorValue': 'blood', 'expression': 'DOWN', 'pvalue': 4.404179e-19}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'groups_369', 'experimentId': 'E-MTAB-62', 'factorValue': 'hypopharynx', 'expression': 'DOWN', 'pvalue': 0.00029437526}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-MTAB-62', 'factorValue': 'colon mucosa', 'expression': 'DOWN', 'pvalue': 9.01669e-07}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-MTAB-62', 'factorValue': 'thymus', 'expression': 'DOWN', 'pvalue': 7.4298646e-17}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'groups_96', 'experimentId': 'E-MTAB-62', 'factorValue': 'brain', 'expression': 'UP', 'pvalue': 0.0}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-MTAB-62', 'factorValue': 'colon', 'expression': 'DOWN', 'pvalue': 2.857151e-26}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'groups_369', 'experimentId': 'E-MTAB-62', 'factorValue': 'small intestine', 'expression': 'DOWN', 'pvalue': 0.008781115}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-MTAB-62', 'factorValue': 'mammary gland', 'expression': 'DOWN', 'pvalue': 2.7153183e-08}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-MTAB-62', 'factorValue': 'quadriceps', 'expression': 'DOWN', 'pvalue': 0.0016316664}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-MTAB-62', 'factorValue': 'myometrium', 'expression': 'UP', 'pvalue': 0.00080523064}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-MTAB-62', 'factorValue': 'larynx', 'expression': 'DOWN', 'pvalue': 1.5346237e-06}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-MTAB-62', 'factorValue': 'uterus', 'expression': 'UP', 'pvalue': 1.5390018e-21}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-MTAB-62', 'factorValue': 'hypopharynx', 'expression': 'DOWN', 'pvalue': 7.44622e-06}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-MTAB-62', 'factorValue': 'tibia', 'expression': 'UP', 'pvalue': 0.0036186767}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'groups_369', 'experimentId': 'E-MTAB-62', 'factorValue': 'testis', 'expression': 'DOWN', 'pvalue': 0.04812776}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'groups_369', 'experimentId': 'E-MTAB-62', 'factorValue': 'cerebellum', 'expression': 'UP', 'pvalue': 0.000399511}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'groups_369', 'experimentId': 'E-MTAB-62', 'factorValue': 'caudate nucleus', 'expression': 'UP', 'pvalue': 9e-44}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'metagroups_6', 'experimentId': 'E-MTAB-62', 'factorValue': 'brain', 'expression': 'UP', 'pvalue': 0.0}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-MTAB-62', 'factorValue': 'umbilical vein', 'expression': 'DOWN', 'pvalue': 0.013103377}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-MTAB-62', 'factorValue': 'cardiac ventricle', 'expression': 'DOWN', 'pvalue': 1.2038082e-05}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'groups_369', 'experimentId': 'E-MTAB-62', 'factorValue': 'frontal cortex', 'expression': 'UP', 'pvalue': 3.1047073e-35}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'groups_369', 'experimentId': 'E-MTAB-62', 'factorValue': 'lymph node', 'expression': 'UP', 'pvalue': 6.941743e-13}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-MTAB-62', 'factorValue': 'cerebellum', 'expression': 'DOWN', 'pvalue': 0.030826267}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'groups_4_blood', 'experimentId': 'E-MTAB-62', 'factorValue': 'blood', 'expression': 'DOWN', 'pvalue': 0.0}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-MTAB-62', 'factorValue': 'tongue', 'expression': 'DOWN', 'pvalue': 0.0022402948}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-MTAB-62', 'factorValue': 'brain', 'expression': 'UP', 'pvalue': 0.0}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-MTAB-62', 'factorValue': 'tonsil', 'expression': 'DOWN', 'pvalue': 0.007815564}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-MTAB-62', 'factorValue': 'kidney', 'expression': 'DOWN', 'pvalue': 3.8331652e-10}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'groups_96', 'experimentId': 'E-MTAB-62', 'factorValue': 'caudate nucleus', 'expression': 'UP', 'pvalue': 3.181819e-36}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-MTAB-62', 'factorValue': 'lymph node', 'expression': 'UP', 'pvalue': 0.00048711654}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-MTAB-62', 'factorValue': 'cervix', 'expression': 'DOWN', 'pvalue': 1.9412683e-17}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'metagroups_6', 'experimentId': 'E-MTAB-62', 'factorValue': 'muscle', 'expression': 'DOWN', 'pvalue': 7.835599e-14}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-MTAB-62', 'factorValue': 'liver', 'expression': 'DOWN', 'pvalue': 7.811436e-10}, {'technologyPlatform': 'A-ENST-3', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-24283', 'factorValue': 'prostate', 'expression': 'DOWN', 'pvalue': 1.9796937e-26}, {'technologyPlatform': 'A-ENST-3', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-24283', 'factorValue': 'brain', 'expression': 'UP', 'pvalue': 1.7826682e-16}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-AFMX-5', 'factorValue': 'adrenal gland', 'expression': 'UP', 'pvalue': 4.7325666e-05}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-AFMX-5', 'factorValue': 'cingulate cortex', 'expression': 'UP', 'pvalue': 0.026130043}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-AFMX-5', 'factorValue': 'testis', 'expression': 'DOWN', 'pvalue': 0.006425173}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-AFMX-5', 'factorValue': 'hypothalamus', 'expression': 'UP', 'pvalue': 0.0053338334}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-AFMX-5', 'factorValue': 'whole brain', 'expression': 'UP', 'pvalue': 1.4180914e-06}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-AFMX-5', 'factorValue': 'adrenal cortex', 'expression': 'UP', 'pvalue': 0.005046457}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-AFMX-5', 'factorValue': 'amygdala', 'expression': 'UP', 'pvalue': 2.3208318e-06}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-AFMX-5', 'factorValue': 'brain', 'expression': 'UP', 'pvalue': 0.0007740216}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-3526', 'factorValue': 'trigeminal ganglion', 'expression': 'UP', 'pvalue': 1.5278668e-12}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-3526', 'factorValue': 'thyroid gland', 'expression': 'DOWN', 'pvalue': 0.00058411027}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-3526', 'factorValue': 'lung', 'expression': 'DOWN', 'pvalue': 0.022793416}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-3526', 'factorValue': 'parietal lobe', 'expression': 'UP', 'pvalue': 1.4526976e-11}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-3526', 'factorValue': 'corpus callosum', 'expression': 'UP', 'pvalue': 4.855762e-09}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-3526', 'factorValue': 'subthalamic nucleus', 'expression': 'UP', 'pvalue': 3.4395705e-17}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-3526', 'factorValue': 'midbrain', 'expression': 'UP', 'pvalue': 3.4437169e-09}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-3526', 'factorValue': 'salivary gland', 'expression': 'DOWN', 'pvalue': 4.9288915e-06}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-3526', 'factorValue': 'amygdala', 'expression': 'UP', 'pvalue': 1.5527924e-23}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-3526', 'factorValue': 'dorsal root ganglion', 'expression': 'UP', 'pvalue': 1.9259039e-10}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-3526', 'factorValue': 'ventral tegmental area', 'expression': 'UP', 'pvalue': 2.114078e-20}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-3526', 'factorValue': 'pituitary gland', 'expression': 'DOWN', 'pvalue': 3.583607e-11}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-3526', 'factorValue': 'adrenal gland cortex', 'expression': 'UP', 'pvalue': 3.419894e-19}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-3526', 'factorValue': 'trachea', 'expression': 'DOWN', 'pvalue': 8.608623e-05}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-3526', 'factorValue': 'vulva', 'expression': 'DOWN', 'pvalue': 1.4239574e-12}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-3526', 'factorValue': 'spleen', 'expression': 'UP', 'pvalue': 0.00027847732}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-3526', 'factorValue': 'hypothalamus', 'expression': 'UP', 'pvalue': 7.368337e-27}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-3526', 'factorValue': 'bronchus', 'expression': 'DOWN', 'pvalue': 6.2420535e-05}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-3526', 'factorValue': 'medulla', 'expression': 'UP', 'pvalue': 1.31106134e-23}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-3526', 'factorValue': 'myometrium', 'expression': 'DOWN', 'pvalue': 0.030321287}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-3526', 'factorValue': 'temporal lobe', 'expression': 'UP', 'pvalue': 2.9953304e-11}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-3526', 'factorValue': 'thalamus', 'expression': 'UP', 'pvalue': 3.3418779e-15}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-3526', 'factorValue': 'tonsil', 'expression': 'DOWN', 'pvalue': 1.9964386e-12}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-3526', 'factorValue': 'skeletal muscle', 'expression': 'DOWN', 'pvalue': 3.7091205e-20}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-3526', 'factorValue': 'ovary', 'expression': 'DOWN', 'pvalue': 5.0478156e-11}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-3526', 'factorValue': 'adipose tissue', 'expression': 'DOWN', 'pvalue': 0.049409356}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-3526', 'factorValue': 'vagina', 'expression': 'DOWN', 'pvalue': 0.0034223283}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-3526', 'factorValue': 'lymph node', 'expression': 'UP', 'pvalue': 9.105629e-09}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-3526', 'factorValue': 'cerebral cortex', 'expression': 'UP', 'pvalue': 7.926423e-12}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-3526', 'factorValue': 'bone marrow', 'expression': 'DOWN', 'pvalue': 7.3046627e-22}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-3526', 'factorValue': 'occipital lobe', 'expression': 'UP', 'pvalue': 1.1738397e-08}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-3526', 'factorValue': 'spinal cord', 'expression': 'UP', 'pvalue': 2.434041e-31}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-3526', 'factorValue': 'substantia nigra', 'expression': 'UP', 'pvalue': 9.4929104e-23}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-3526', 'factorValue': 'esophagus', 'expression': 'DOWN', 'pvalue': 0.00020646081}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-3526', 'factorValue': 'frontal lobe', 'expression': 'UP', 'pvalue': 5.0762332e-11}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-3526', 'factorValue': 'hippocampus', 'expression': 'UP', 'pvalue': 3.0278377e-12}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-3526', 'factorValue': 'heart ventricle', 'expression': 'DOWN', 'pvalue': 0.00019986532}, {'technologyPlatform': 'A-AFFY-1', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-803', 'factorValue': 'spleen', 'expression': 'UP', 'pvalue': 0.04559776}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-13911', 'factorValue': 'stomach', 'expression': 'DOWN', 'pvalue': 0.02985127}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-20081', 'factorValue': 'cervix', 'expression': 'UP', 'pvalue': 1.2328218e-07}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-20081', 'factorValue': 'mammary gland', 'expression': 'DOWN', 'pvalue': 1.2328218e-07}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'cell_type', 'experimentId': 'E-MEXP-2488', 'factorValue': 'articular cartilage', 'expression': 'UP', 'pvalue': 0.015366495}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'material_type', 'experimentId': 'E-GEOD-9171', 'factorValue': 'organism_part', 'expression': 'UP', 'pvalue': 9.653334e-06}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'material_type', 'experimentId': 'E-GEOD-9171', 'factorValue': 'organism_part', 'expression': 'UP', 'pvalue': 9.653334e-06}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-9196', 'factorValue': 'prostate', 'expression': 'DOWN', 'pvalue': 2.0058445e-05}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-9196', 'factorValue': 'peripheral blood', 'expression': 'DOWN', 'pvalue': 7.583237e-07}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-9531', 'factorValue': 'testis', 'expression': 'DOWN', 'pvalue': 0.02204359}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-9531', 'factorValue': 'cerebral cortex', 'expression': 'UP', 'pvalue': 1.3771034e-05}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-9531', 'factorValue': 'thymus', 'expression': 'DOWN', 'pvalue': 0.00030022074}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-MTAB-69', 'factorValue': 'cerebrospinal fluid', 'expression': 'UP', 'pvalue': 1.7363807e-06}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-2004', 'factorValue': 'spleen', 'expression': 'UP', 'pvalue': 0.004405689}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-2004', 'factorValue': 'kidney', 'expression': 'DOWN', 'pvalue': 0.00089061377}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-2240', 'factorValue': 'ventricular myocardium', 'expression': 'DOWN', 'pvalue': 0.00015838639}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-2240', 'factorValue': 'atrial myocardium', 'expression': 'UP', 'pvalue': 0.00015838639}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-8167', 'factorValue': 'small intestine', 'expression': 'DOWN', 'pvalue': 5.7003243e-05}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-8167', 'factorValue': 'stomach', 'expression': 'UP', 'pvalue': 5.7003243e-05}, {'technologyPlatform': 'A-AFFY-1', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'cell_type', 'experimentId': 'E-GEOD-3026', 'factorValue': 'whole blood', 'expression': 'UP', 'pvalue': 1.5171886e-13}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-TABM-145', 'factorValue': 'adrenal gland', 'expression': 'UP', 'pvalue': 8.322293e-05}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-TABM-145', 'factorValue': 'cingulate cortex', 'expression': 'UP', 'pvalue': 0.032085206}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-TABM-145', 'factorValue': 'testis', 'expression': 'DOWN', 'pvalue': 0.015120312}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-TABM-145', 'factorValue': 'hypothalamus', 'expression': 'UP', 'pvalue': 0.007204588}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-TABM-145', 'factorValue': 'whole brain', 'expression': 'UP', 'pvalue': 2.9735847e-06}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-TABM-145', 'factorValue': 'adrenal cortex', 'expression': 'UP', 'pvalue': 0.0068354467}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-TABM-145', 'factorValue': 'amygdala', 'expression': 'UP', 'pvalue': 4.754347e-06}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-TABM-145', 'factorValue': 'brain', 'expression': 'UP', 'pvalue': 0.0011688238}, {'technologyPlatform': 'A-ENST-3', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-MTAB-513', 'factorValue': 'brain', 'expression': 'UP', 'pvalue': 0.0006164182}, {'technologyPlatform': 'A-ENST-3', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-MTAB-513', 'factorValue': 'prostate', 'expression': 'UP', 'pvalue': 0.01729891}, {'technologyPlatform': 'A-ENST-3', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-MTAB-513', 'factorValue': 'skeletal muscle', 'expression': 'DOWN', 'pvalue': 1.1980677e-07}, {'technologyPlatform': 'A-ENST-3', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-MTAB-513', 'factorValue': 'ovary', 'expression': 'UP', 'pvalue': 0.037471082}, {'technologyPlatform': 'A-ENST-3', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-MTAB-513', 'factorValue': 'adipose', 'expression': 'UP', 'pvalue': 0.0013151687}, {'technologyPlatform': 'A-ENST-3', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-MTAB-513', 'factorValue': 'liver', 'expression': 'DOWN', 'pvalue': 0.027120614}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-MTAB-24', 'factorValue': 'testis', 'expression': 'DOWN', 'pvalue': 0.035364613}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-MTAB-24', 'factorValue': 'hypothalamus', 'expression': 'UP', 'pvalue': 0.01676802}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-MTAB-24', 'factorValue': 'adrenal gland', 'expression': 'UP', 'pvalue': 0.0011531377}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-MTAB-24', 'factorValue': 'blood', 'expression': 'DOWN', 'pvalue': 0.004815153}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-MTAB-24', 'factorValue': 'salivary gland', 'expression': 'DOWN', 'pvalue': 0.02053008}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-MTAB-24', 'factorValue': 'amygdala', 'expression': 'UP', 'pvalue': 0.0001963649}, {'technologyPlatform': 'A-AFFY-1', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-1402', 'factorValue': 'peripheral blood', 'expression': 'DOWN', 'pvalue': 1.13358794e-07}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-AFMX-6', 'factorValue': 'caudate nucleus', 'expression': 'UP', 'pvalue': 3.2838877e-06}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-AFMX-6', 'factorValue': 'cerebellum', 'expression': 'DOWN', 'pvalue': 6.023949e-22}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-MEXP-433', 'factorValue': 'blood', 'expression': 'DOWN', 'pvalue': 0.046527352}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-MTAB-25', 'factorValue': 'adrenal gland', 'expression': 'UP', 'pvalue': 2.0328798e-05}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-MTAB-25', 'factorValue': 'blood', 'expression': 'DOWN', 'pvalue': 7.5516073e-06}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-MTAB-25', 'factorValue': 'salivary gland', 'expression': 'DOWN', 'pvalue': 0.026166877}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-MTAB-25', 'factorValue': 'amygdala', 'expression': 'UP', 'pvalue': 1.6430526e-07}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-MTAB-25', 'factorValue': 'testis', 'expression': 'DOWN', 'pvalue': 0.0018278456}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-MTAB-25', 'factorValue': 'hypothalamus', 'expression': 'UP', 'pvalue': 0.0021846734}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-MTAB-25', 'factorValue': 'brain', 'expression': 'UP', 'pvalue': 0.00017227749}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-MTAB-25', 'factorValue': 'olfactory bulb', 'expression': 'UP', 'pvalue': 0.044298626}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-MTAB-25', 'factorValue': 'bone marrow', 'expression': 'DOWN', 'pvalue': 0.04899348}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-MTAB-25', 'factorValue': 'spinal cord', 'expression': 'UP', 'pvalue': 0.03662241}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-13319', 'factorValue': 'myometrium', 'expression': 'DOWN', 'pvalue': 0.0010488235}, {'technologyPlatform': 'A-AFFY-44', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-TABM-130', 'factorValue': 'testis', 'expression': 'DOWN', 'pvalue': 0.021123799}, {'technologyPlatform': 'A-AFFY-33', 'geneName': 'ENSG00000162512', 'experimentalFactor': 'organism_part', 'experimentId': 'E-GEOD-3982', 'factorValue': 'cord blood', 'expression': 'UP', 'pvalue': 0.02564167}], 'transcripts': [{'status': 'KNOWN', 'xrefs': [{'dbDisplayName': 'Ensembl gene', 'id': 'ENSG00000162512', 'dbName': 'ensembl_gene'}, {'dbDisplayName': 'Vega gene', 'id': 'SDC3', 'dbName': 'vega_gene'}, {'dbDisplayName': 'Ensembl transcript', 'id': 'ENST00000336798', 'dbName': 'ensembl_transcript'}, {'dbDisplayName': 'Ensembl protein', 'id': 'ENSP00000338346', 'dbName': 'ensembl_protein'}, {'dbDisplayName': 'InterPro', 'id': 'IPR003585', 'dbName': 'interpro'}, {'dbDisplayName': 'InterPro', 'id': 'IPR027789', 'dbName': 'interpro'}, {'dbDisplayName': 'Vega transcript', 'id': 'OTTHUMT00000102016', 'dbName': 'vega_transcript'}, {'dbDisplayName': 'Vega transcript', 'id': 'SDC3-001', 'dbName': 'vega_transcript'}, {'dbDisplayName': 'UniProtKB/TrEMBL', 'id': 'D3DPN2', 'dbName': 'uniprotkb/trembl'}, {'dbDisplayName': 'UCSC Stable ID', 'id': 'uc001bsd.2', 'dbName': 'ucsc_stable_id'}, {'dbDisplayName': 'UCSC Stable ID', 'id': 'uc001bsd', 'dbName': 'ucsc_stable_id'}, {'dbDisplayName': 'Human Protein Atlas', 'id': 'CAB025786', 'dbName': 'human_protein_atlas'}, {'dbDisplayName': 'Human Protein Atlas', 'id': 'HPA017087', 'dbName': 'human_protein_atlas'}, {'dbDisplayName': 'European Nucleotide Archive', 'id': 'AL445235', 'dbName': 'european_nucleotide_archive'}, {'dbDisplayName': 'European Nucleotide Archive', 'id': 'CH471059', 'dbName': 'european_nucleotide_archive'}, {'dbDisplayName': 'GO', 'id': 'GO:0016021', 'dbName': 'go'}, {'dbDisplayName': 'HGNC transcript name', 'id': 'SDC3-001', 'dbName': 'hgnc_transcript_name'}, {'dbDisplayName': 'Vega translation', 'id': '139894', 'dbName': 'vega_translation'}, {'dbDisplayName': 'Vega translation', 'id': 'OTTHUMP00000040576', 'dbName': 'vega_translation'}, {'dbDisplayName': 'GOSlim GOA', 'id': 'GO:0005575', 'dbName': 'goslim_goa'}, {'dbDisplayName': 'INSDC protein ID', 'id': 'EAX07636.1', 'dbName': 'insdc_protein_id'}, {'dbDisplayName': 'INSDC protein ID', 'id': 'EAX07636', 'dbName': 'insdc_protein_id'}, {'dbDisplayName': 'INSDC protein ID', 'id': 'EAX07638.1', 'dbName': 'insdc_protein_id'}, {'dbDisplayName': 'INSDC protein ID', 'id': 'EAX07638', 'dbName': 'insdc_protein_id'}, {'dbDisplayName': 'Havana translation', 'id': 'OTTHUMP00000040576', 'dbName': 'havana_translation'}, {'dbDisplayName': 'Havana transcript', 'id': 'OTTHUMT00000102016', 'dbName': 'havana_transcript'}, {'dbDisplayName': 'UniParc', 'id': 'UPI000013571A', 'dbName': 'uniparc'}, {'dbDisplayName': 'PrimeView', 'id': '11739277_at', 'dbName': 'primeview'}, {'dbDisplayName': 'U133_X3P', 'id': 'g7662137_3p_at', 'dbName': 'u133_x3p'}, {'dbDisplayName': 'U133_X3P', 'id': 'Hs2.158287.2.S1_3p_s_at', 'dbName': 'u133_x3p'}, {'dbDisplayName': 'HG-U133A_2', 'id': '202898_at', 'dbName': 'hg_u133a_2'}, {'dbDisplayName': 'HG-U133A', 'id': '202898_at', 'dbName': 'hg_u133a'}, {'dbDisplayName': 'HG-U133_Plus_2', 'id': '202898_at', 'dbName': 'hg_u133_plus_2'}, {'dbDisplayName': 'PrimeView', 'id': '11739276_at', 'dbName': 'primeview'}, {'dbDisplayName': 'HG-U95Av2', 'id': '32092_at', 'dbName': 'hg_u95av2'}, {'dbDisplayName': 'HG-U95A', 'id': '32092_at', 'dbName': 'hg_u95a'}, {'dbDisplayName': 'HG-U133_Plus_2', 'id': '1554864_a_at', 'dbName': 'hg_u133_plus_2'}, {'dbDisplayName': 'UniProtKB ACC', 'id': 'D3DPN2', 'dbName': 'uniprotkb_acc'}, {'dbDisplayName': 'UniProtKB ID', 'id': 'D3DPN2_HUMAN', 'dbName': 'uniprotkb_id'}], 'end': 31351587, 'name': 'SDC3-001', 'exons': [{'exonNumber': 1, 'end': 31351587, 'genomicCodingEnd': 31350094, 'sequence': 'CTGAGCCACCTCTGTGGGTCCAGGGGCAGTGGTCCCCAGGGGCAGGGTGCTCCTCTCAGGGATGTCAGGCTCCTGGGTGGTGGCCGGCCTGGGAAGGGCTCTTGGCCGGGAGGTAGCTGTGCTGACCAGCCTGGGTGTTGGGGCCTCGGTGTCCAAGACAGCCGCCGTGGTGGGCGGGGAGGGCGCCTCGGGGGTAGTGGCCCGTGCCGTAGCCACTGTGGTCAGTGGGAGAGGCAGAAGCCTCCGTACGCCAGTGGTCCTTATAACAGCAGTGGTGGCCGTAAAAGGGGGTGCTGCAGGGGTGCTGGGGGTGGCGGTGGCCACTGTGGCAGGCACTGTGGCCACAGTCGGGTCCCCTGTGCTTGTGGCAGCAGTGGTAGCCATGGTAGTGGAGACGGTGGTGGCTCTCTGGCTGGGCTCTTCCGGGACTTCTGTCACCACCAGGGGGCTGGTGGCTGGCTCCAGGGTGGGGCGCTCAGAGGGGAGCTCTTCAAATGGTGTGCCCACAGGCTGGATGTTCGTGGTGGGCAGCACCGCAGGTGTGGTGGACACCGCCAGGGCTACATCTGGGCTGAAGCGCATGGCTGTCTCAATGCCCGACTCCTGCTCGAAGTCTGAGGGGGTGGGGGAGAGGGAGAGAGCTAGGGAGCTGGGTGGTTGTGAGGGGCATGAGGATCCCAGGTAAGCAATGGCCATCAAGATTAGGTCTCCCAACCCCCTCTCTTTACCCAATTTTCCCAGAAAAGATGAGAGAAAGGAGGAAGGCACAGCCCAGCTAAAGGTGGTCAGTTGCTGATGTTCCCCAACTTCTCTCTGCCAAGTCAAAAATTCTGGGGGCCGCCTCTCCCGGGAAGCCTTCCTTGACTATTCCTGCCCACCCAGCCTACAGTTTCTATGAGGTTGAATCCAGGCAGCAGCAACTGAGGCGCTACTGGCTGCAAAACTTGCTGGGGCTTGCAGGGGAACACAGGAGTGGCATTCTGGGAAGAGTCAGACCCCAAAGGCACCCCTACCACAAGCTCAAGGCAGGGGTGGTACACTAAGGGCTTCCCCCAGAGGCAGAGGCGGAGGGTAAAAGGGAAAAGAAGCCCTTGAGGCAGGGGAACTGCTTGAGCAATCTGGCTGACGCAAAGCCGGGACAGTGAAGGAACTTGGGAGGAAATGAGATGGGGAGTAGGGGATGGGGGAGGGAGAAGCCACAGCCAGCTCCTGGGCTCGGAACCAGGCAGGAGGGAGGGGAGCCAGGGAACTTTGCGAATAGAGATGTGACCCAATATAAACGGGTTTTACAAAGATTAATTTGAAAGAGGCTCAAAGGACTTGGCTAAGGAGGGGAGACCAGAGGCGAGGGCTGTGGGGAGCCAGCTCTGTGGCGTGCAGACCCCGTACCATCTCCTCAGATGCCAGCCCGTGCCCTCACTGGGCCCAGTCTCAGCTGCCTTCTTTTTGCTACCATTTTGAGAGCTCCTCCTCTGTGCCAGACCCCAGCTTCCTATCCCAAACCCTCCTAGAGGCACTGAGAAGAAGTCGTATTTCTCACCATCCACAGGTGAAAATACAGGGATTCAGGGAGGGGGAGCACCGAGGGGCACACAGTTGCTACATGGCAGAGTGGGGTTCGCGGTGCCCTTCTCTCCCGAGATTCTGCTAGACCCAGCTGACCTGGCTCCCCTTCCCCAGGGCGGGGCCATCCCAGGCACCACTTGAAGCACCTGCCCTGTGTCATCACTGCCCTAACCCCACCATTGGCCACAGCTTATTGCACCTGACGGGACCACCGGAACCAAGCAAGGTCTGCAGAGAAAGCCACATAGCACACACAAAGATGCAGACGTGGGACCCTGGAGACCTGGACATTCTGGGCCCTGAGGTCCTCCCAGGTCTTGTTCTATCCCCAGAAGGATGTTCTGCCCTTCTTGTTCTGGGGATCCAGAGCAAGAAGAACTTGCCTGACCCAGGCAGTGAATGCCCCCTGCCTCACTGAAGCAAGCCCCCCGTGGGCTTCTCAGAGTTGAGGCTGGATACAGACTGGTCACTGCCCCCAGGCAGAGGTAGGGAGGGGGGTACTTACAGCCCGAGCCCGACCCCGAGTAGAGGTCATCCAGTTCATCATCGGGAAAGGAGTCATCATCCCCAGAGCCCTCCAGGTCCACGGGTCTCTCGAAGTTCTCACTGCGCCAGCGCTGGGC', 'cdsEnd': 696, 'cdnaCodingEnd': 2189, 'start': 31349399, 'phase': 0, 'strand': '-', 'genomicCodingStart': 31349399, 'cdnaCodingStart': 1494, 'cdsStart': 1, 'id': 'ENSE00001909382', 'chromosome': '1'}, {'exonNumber': 2, 'end': 31347435, 'genomicCodingEnd': 31347435, 'sequence': 'CTACGAGCACCTCCTTCCGCTCCAGGATACTCTTCTGAGGCAGCTGAGCAGCTGAGCTGCCCGAGTCGATGGCATTGTCCAGGAGGCCAGGGCCCGGGCGGGCACCCTTGGGCAGTGTCCCAGGTGGAGATGATGCCTTGGCCGCAGCCCCTCCCACAGCTACCACCTCATTGGCTGTGTCTGGTTGTGTGGTCTCTTCTTCTGGCAGCTCGAAGTCTCCACTGGGCCCCCCACTCACCGGAACCTCTGGCTCATCCCGGATTGTGGTCAGGAAGGTCTCTGGAGTTGGGGT', 'cdsEnd': 988, 'cdnaCodingEnd': 2481, 'start': 31347144, 'phase': 0, 'strand': '-', 'genomicCodingStart': 31347144, 'cdnaCodingStart': 2190, 'cdsStart': 697, 'id': 'ENSE00001065952', 'chromosome': '1'}, {'exonNumber': 3, 'end': 31346224, 'genomicCodingEnd': 31346224, 'sequence': 'CATTTCAGCTTAATTTTATTTCCTCTTATAAATGGGCACAGCACAGGAAGTGTTAAAAAAACAAACAAACAAAAAAAAAAAAAAAAAAAAAAAAACAAAAACAAAACCAGTTCCTTCACAAGGCTGGAACAGGAGAGTACCCGCAGTGGGGCAGGCGCCTTGGTCTCTTTTTTCCACTGTCTTTTTCTTTTGTTTTTCTTATTTAAGGTTTTGGCCATGAACTCAGGACAGGTATGGTTAATAAACAGGTTACAGGGGAGAGAAGGGGCAGGGAAGGCCTGGGGGAGGGAATGGCAGACCCCCACCCACCCCAGGCAGGTTCTGTACAGGAGAAAGGACTCACAGGAGGGAGGGACACTGTCTTCAGGGGGCTCTCTGGAGCCACGCTGCCTACGAAAAATATTTACATGCATTTGCCACGCTGAGGCCAGGGTCACTGTGGTGCCAGGCAGGCACCTGGGGGATGCTGGGGCCATCGGCTCTCAGATGGCAACTCCCAGGGCCCAGTCTCGATGCCTCTGTAAATCTGTACAGTTTGCGGGCTTCTATTTACAGGCAAGAGGCCTGGGGAGGCAAGTCCAGGGTTGTAGTTGTTGGGAGAAGAAATCCAGAGAACACAGGAGGCAGCCACTCCTACCCCATGAGGCAGAGGGTCTGCTCCCTGTGTCCAGGGGCCCCCACCAGGAGGCCTGACAGGCGGCTTTGCCAACCCCAGGGGGGTTTGGCCCACACACCCTAAGCCCTGCCCAGCCCTGGTTGCCACCCACATGCCTCCAGCGATCAAGGGGACCAGTCTTTCAGGCAAGGCCCCCATCTGGCCTCCTGGCCTCCTGGAGACAGGGTCTGGGCTCTCCAGGTCCTGGCCTGCCTCGTGCTCTGGCAGCCAAGGCCCCAGAGGCTCTCAAGCCACAGAAGCTCCCTCTCATTTGGAACTCCCTGTGCTTCCAGCAAATGCCAAAGCCCCTCAGAACACTCCATCACAGGCAGGGGTAGGGGGACATGAGGGCCCTGCACCCACATTGCACCTGGGAGAGCCTAGCTGGTCCTCACTGAACTCTCTTGGACTGCCTTGCCCCGGTCAGGCCGGCCAGGGCAGATTTGGGCTGGTCAGACTCCTCATCCTCAGGAGGATAAAGCCTGGACATCTGCCTTGGGTCCAGGGATCCATGAACAAGGCCCCTGGCCTCTTCTCTCAAATGCTAAGGACACAGAGAAGAGAAGCCAGTGCCTGGAGCCCAAGCCCCAAATCAGAAGCCAACCCCTGGGATGTGAGGAGCCAGGCCTGCCGGGGCCACCCCCACCATTGGCTCCAGCCCTACTGAGAAACTGCACCCACTGTTGGGTCTCCCACCTGGGGTCCAGCATCTTCTGGGGCTGGGGGCCCAAGCCCTTTTCTCCTCTATCCTCCCTGGTTTCTCAGCCTCGGCCTGCCCAGGCCGTCTCACCAGAGCTGTGCTCTCCAAGACAGCAGCACCCCAGGGAGCAGGGTAGGGAGGCTGAGCCTTGTGGTCTGTGGCCCCAGGACCCAGCCCTTCTGCTCCAAAGATGACTGAGGCCAACCCGCCCCCTCCAGATATCAGGGGCCCCCCATGCCCACTCTTCTAAGGCTGGGTCCACCTGGCTTCCTCACAAGCCTCTGGGCCCTGTGAAGGAGGGTTTTGGGACTGGAAGATGGAGCCCAGCCTGGAAAAGACAGGCTGTGGGACAGCCCCTGGAACCTCCCCCTCACTGCCTACACACCGCTACCCCTCATCCTGCAGAAATCTGCTGCCAGGGCATCTTGAAAAGGGCCCTGAAATAAAACCTGCCTTCCTGACTTGAATCTGGGATGTGGGTGAGGGGTGGGGGTGTGAGTGCCAGCCAATCGCAACTCACACCACATCCCTTTGGCTCCAAGAGGCCCCCTGCCAAGCACACCCTCCCCAAAAGATCTGTGACCCCACATTTAAAATACCGATGGAAATAGCCCTACTTGCTAGGTAACAAAGGAAGTAACCCCTCCCCCACTATCACCTGGTCTCATCCCTCAAACCCTGACCTCGGGGCCTGAGGGATCTGCAGGGGCTGCTTCCAGCCATGGCCCCTGAAGCTGCAGCCAGAATTGTTTGGCCAAATAGGTGAGGGGGTGTCCACAGGGAGGGCCTCTGGGCAGGTGGGCTGAGGTTGGCCTGCCAGGCAGAGGGCAGAGGGTGCGGAGGGCCCGCCCTCACAGGCACTTTGGAGACTTGTGTCCTGGGAGGCAGAGTCAGCCCCCTAGCTCAAAGCAGGAAGGGGACACAGGGAGATAAAGGAGCCCAACCACATGCCCCCTCCCTGCCCTGGGCCTTCCGTCCTGGGAGACCCAAGACCCCCCAACAACCTGGGGCCAAATTTCCTTCCTCAGCCTTAGAGGAGCCCCCAGGCTCCCAGCTAGTGGGGGTCTGGCCCCAAACCTCCCCCTCTGCCAGCTGCGGTGGGGAGGAAGCAGGTAGGGGTGAAGCCAGGCCCACCTGCATGCAATGCCCTAAAAGGGCTGTGGCCCCACACTTTTTCCGAGAAAGGCAAGGGCCTGCCTGTTTCCCTCCAGCATTGAGAGCAGGTCATGTGGAGTGAGACTGTGCATCCACATGGGATTGTGTCTGACACTGGCTGGGGTTGGCGGCTGCATGGTTGGTGTGGGCACCATGGCATGGGACTGAGTATGACGGGGCAACTTAGGGGGACCCAATATGGGCTGATTGTTCTGGCTCGATTCCACCCTCCCCAGTAAGCCTGAAAGCTGGAGACAATGTGTGTGGTGCCAGAGTGTGGGTGTATTTGGGGTAGGAGGAGGCCACACTGTCACTGTCATGTGACCATGACTAGTGACTTGCATTGCAGTACGTGTCTGGGGGTGTGTAAGTGATGCATGAGGATAAACATTCTTGGAAGGACGCGTGTGTTCTGTGATATGTCTTGATTGGCTGGGCGGTCAGGATTGCGTATGGTTTTGTCATTGCATGCTTTTGTCTTGTGTGTGACTGAGTGAAAATATGGTGATAGTGTGGGCAATGGTGTCTGTGCAGAGTCCCCTCATAGGAGGGACATCAGAGCAGCCCCTCCTCACCAGTGGCTGCCCCAGCACCCTCAGGAAGCTGTTTCTTGGGGGAAGATGCAGAAAGAAATGAAGTCTGGGTACATGTGTACTTGGCAGGCAAGAGGAGAGATTCAACAACCCCAGAGAGACCAGGACAAAACAGGCTGGTGACAAGGGACACCCTCTCACCCAGCTAGAGAGAGGCCCTGGGATACGAGCAAGAGGTTGCAGTGTCTAGATGATTTCAAGGGCTGTGTTTACCAAATGTTTGTCCTGGAAACCAGCCTGAGTGCCTCTCTGCCCCAAAAAGGAGATCTCAGTGAGCACTGTGGGTGCCAAGTCAGGGCTCAGGCTCATCTCAAGCCCCACCCTTTCTTCCACCACCAGCCAATCAGGAGCTTTCTTCCTCCCATCCATCTGACATGAGGTCCTGAAGCCCCAGACTGGTGGCAGGGATGAGGGGAACAAGAGATGAGCTCGTAAGGGCACAGTCTGGGGCAGATGGCAGCAGCCCCTCTTCCTCGGGGAAGATCTGTGTGAGGCTGGCAGCCTGGGCAGACCTTGGGAGAGAGGGCAGAGAAGAACTGGGGCCAGGTTCCAGGCCCAGTCCCAGGCTTGGGCTGGTGGGGCCAGGCTGGGGACTGGACAGCAGGGTGGTGTTGAGGCTGCAGGGAGGCACTGTGGCTCCACTAGGCATAGAACTCCTCCTGCTTGTCAGGCTTCTGGTATGTGACGCTCGCCTGCTTGGGTTCCTCCAGCGTGTAGCTGCCCTCATCCTTTTTCTTCATACGATAGATGAGCAGTGTGACCAAGAAGGCAGCAAAGAGGGCGCCCACCACCCCGCCCACAATCACAG', 'cdsEnd': 1155, 'cdnaCodingEnd': 2648, 'start': 31342314, 'phase': 2, 'strand': '-', 'genomicCodingStart': 31346058, 'cdnaCodingStart': 2482, 'cdsStart': 989, 'id': 'ENSE00001857328', 'chromosome': '1'}], 'genomicCodingEnd': 31350094, 'cDnaSequence': 'GCCCAGCGCTGGCGCAGTGAGAACTTCGAGAGACCCGTGGACCTGGAGGGCTCTGGGGATGATGACTCCTTTCCCGATGATGAACTGGATGACCTCTACTCGGGGTCGGGCTCGGGCTGTAAGTACCCCCCTCCCTACCTCTGCCTGGGGGCAGTGACCAGTCTGTATCCAGCCTCAACTCTGAGAAGCCCACGGGGGGCTTGCTTCAGTGAGGCAGGGGGCATTCACTGCCTGGGTCAGGCAAGTTCTTCTTGCTCTGGATCCCCAGAACAAGAAGGGCAGAACATCCTTCTGGGGATAGAACAAGACCTGGGAGGACCTCAGGGCCCAGAATGTCCAGGTCTCCAGGGTCCCACGTCTGCATCTTTGTGTGTGCTATGTGGCTTTCTCTGCAGACCTTGCTTGGTTCCGGTGGTCCCGTCAGGTGCAATAAGCTGTGGCCAATGGTGGGGTTAGGGCAGTGATGACACAGGGCAGGTGCTTCAAGTGGTGCCTGGGATGGCCCCGCCCTGGGGAAGGGGAGCCAGGTCAGCTGGGTCTAGCAGAATCTCGGGAGAGAAGGGCACCGCGAACCCCACTCTGCCATGTAGCAACTGTGTGCCCCTCGGTGCTCCCCCTCCCTGAATCCCTGTATTTTCACCTGTGGATGGTGAGAAATACGACTTCTTCTCAGTGCCTCTAGGAGGGTTTGGGATAGGAAGCTGGGGTCTGGCACAGAGGAGGAGCTCTCAAAATGGTAGCAAAAAGAAGGCAGCTGAGACTGGGCCCAGTGAGGGCACGGGCTGGCATCTGAGGAGATGGTACGGGGTCTGCACGCCACAGAGCTGGCTCCCCACAGCCCTCGCCTCTGGTCTCCCCTCCTTAGCCAAGTCCTTTGAGCCTCTTTCAAATTAATCTTTGTAAAACCCGTTTATATTGGGTCACATCTCTATTCGCAAAGTTCCCTGGCTCCCCTCCCTCCTGCCTGGTTCCGAGCCCAGGAGCTGGCTGTGGCTTCTCCCTCCCCCATCCCCTACTCCCCATCTCATTTCCTCCCAAGTTCCTTCACTGTCCCGGCTTTGCGTCAGCCAGATTGCTCAAGCAGTTCCCCTGCCTCAAGGGCTTCTTTTCCCTTTTACCCTCCGCCTCTGCCTCTGGGGGAAGCCCTTAGTGTACCACCCCTGCCTTGAGCTTGTGGTAGGGGTGCCTTTGGGGTCTGACTCTTCCCAGAATGCCACTCCTGTGTTCCCCTGCAAGCCCCAGCAAGTTTTGCAGCCAGTAGCGCCTCAGTTGCTGCTGCCTGGATTCAACCTCATAGAAACTGTAGGCTGGGTGGGCAGGAATAGTCAAGGAAGGCTTCCCGGGAGAGGCGGCCCCCAGAATTTTTGACTTGGCAGAGAGAAGTTGGGGAACATCAGCAACTGACCACCTTTAGCTGGGCTGTGCCTTCCTCCTTTCTCTCATCTTTTCTGGGAAAATTGGGTAAAGAGAGGGGGTTGGGAGACCTAATCTTGATGGCCATTGCTTACCTGGGATCCTCATGCCCCTCACAACCACCCAGCTCCCTAGCTCTCTCCCTCTCCCCCACCCCCTCAGACTTCGAGCAGGAGTCGGGCATTGAGACAGCCATGCGCTTCAGCCCAGATGTAGCCCTGGCGGTGTCCACCACACCTGCGGTGCTGCCCACCACGAACATCCAGCCTGTGGGCACACCATTTGAAGAGCTCCCCTCTGAGCGCCCCACCCTGGAGCCAGCCACCAGCCCCCTGGTGGTGACAGAAGTCCCGGAAGAGCCCAGCCAGAGAGCCACCACCGTCTCCACTACCATGGCTACCACTGCTGCCACAAGCACAGGGGACCCGACTGTGGCCACAGTGCCTGCCACAGTGGCCACCGCCACCCCCAGCACCCCTGCAGCACCCCCTTTTACGGCCACCACTGCTGTTATAAGGACCACTGGCGTACGGAGGCTTCTGCCTCTCCCACTGACCACAGTGGCTACGGCACGGGCCACTACCCCCGAGGCGCCCTCCCCGCCCACCACGGCGGCTGTCTTGGACACCGAGGCCCCAACACCCAGGCTGGTCAGCACAGCTACCTCCCGGCCAAGAGCCCTTCCCAGGCCGGCCACCACCCAGGAGCCTGACATCCCTGAGAGGAGCACCCTGCCCCTGGGGACCACTGCCCCTGGACCCACAGAGGTGGCTCAGACCCCAACTCCAGAGACCTTCCTGACCACAATCCGGGATGAGCCAGAGGTTCCGGTGAGTGGGGGGCCCAGTGGAGACTTCGAGCTGCCAGAAGAAGAGACCACACAACCAGACACAGCCAATGAGGTGGTAGCTGTGGGAGGGGCTGCGGCCAAGGCATCATCTCCACCTGGGACACTGCCCAAGGGTGCCCGCCCGGGCCCTGGCCTCCTGGACAATGCCATCGACTCGGGCAGCTCAGCTGCTCAGCTGCCTCAGAAGAGTATCCTGGAGCGGAAGGAGGTGCTCGTAGCTGTGATTGTGGGCGGGGTGGTGGGCGCCCTCTTTGCTGCCTTCTTGGTCACACTGCTCATCTATCGTATGAAGAAAAAGGATGAGGGCAGCTACACGCTGGAGGAACCCAAGCAGGCGAGCGTCACATACCAGAAGCCTGACAAGCAGGAGGAGTTCTATGCCTAGTGGAGCCACAGTGCCTCCCTGCAGCCTCAACACCACCCTGCTGTCCAGTCCCCAGCCTGGCCCCACCAGCCCAAGCCTGGGACTGGGCCTGGAACCTGGCCCCAGTTCTTCTCTGCCCTCTCTCCCAAGGTCTGCCCAGGCTGCCAGCCTCACACAGATCTTCCCCGAGGAAGAGGGGCTGCTGCCATCTGCCCCAGACTGTGCCCTTACGAGCTCATCTCTTGTTCCCCTCATCCCTGCCACCAGTCTGGGGCTTCAGGACCTCATGTCAGATGGATGGGAGGAAGAAAGCTCCTGATTGGCTGGTGGTGGAAGAAAGGGTGGGGCTTGAGATGAGCCTGAGCCCTGACTTGGCACCCACAGTGCTCACTGAGATCTCCTTTTTGGGGCAGAGAGGCACTCAGGCTGGTTTCCAGGACAAACATTTGGTAAACACAGCCCTTGAAATCATCTAGACACTGCAACCTCTTGCTCGTATCCCAGGGCCTCTCTCTAGCTGGGTGAGAGGGTGTCCCTTGTCACCAGCCTGTTTTGTCCTGGTCTCTCTGGGGTTGTTGAATCTCTCCTCTTGCCTGCCAAGTACACATGTACCCAGACTTCATTTCTTTCTGCATCTTCCCCCAAGAAACAGCTTCCTGAGGGTGCTGGGGCAGCCACTGGTGAGGAGGGGCTGCTCTGATGTCCCTCCTATGAGGGGACTCTGCACAGACACCATTGCCCACACTATCACCATATTTTCACTCAGTCACACACAAGACAAAAGCATGCAATGACAAAACCATACGCAATCCTGACCGCCCAGCCAATCAAGACATATCACAGAACACACGCGTCCTTCCAAGAATGTTTATCCTCATGCATCACTTACACACCCCCAGACACGTACTGCAATGCAAGTCACTAGTCATGGTCACATGACAGTGACAGTGTGGCCTCCTCCTACCCCAAATACACCCACACTCTGGCACCACACACATTGTCTCCAGCTTTCAGGCTTACTGGGGAGGGTGGAATCGAGCCAGAACAATCAGCCCATATTGGGTCCCCCTAAGTTGCCCCGTCATACTCAGTCCCATGCCATGGTGCCCACACCAACCATGCAGCCGCCAACCCCAGCCAGTGTCAGACACAATCCCATGTGGATGCACAGTCTCACTCCACATGACCTGCTCTCAATGCTGGAGGGAAACAGGCAGGCCCTTGCCTTTCTCGGAAAAAGTGTGGGGCCACAGCCCTTTTAGGGCATTGCATGCAGGTGGGCCTGGCTTCACCCCTACCTGCTTCCTCCCCACCGCAGCTGGCAGAGGGGGAGGTTTGGGGCCAGACCCCCACTAGCTGGGAGCCTGGGGGCTCCTCTAAGGCTGAGGAAGGAAATTTGGCCCCAGGTTGTTGGGGGGTCTTGGGTCTCCCAGGACGGAAGGCCCAGGGCAGGGAGGGGGCATGTGGTTGGGCTCCTTTATCTCCCTGTGTCCCCTTCCTGCTTTGAGCTAGGGGGCTGACTCTGCCTCCCAGGACACAAGTCTCCAAAGTGCCTGTGAGGGCGGGCCCTCCGCACCCTCTGCCCTCTGCCTGGCAGGCCAACCTCAGCCCACCTGCCCAGAGGCCCTCCCTGTGGACACCCCCTCACCTATTTGGCCAAACAATTCTGGCTGCAGCTTCAGGGGCCATGGCTGGAAGCAGCCCCTGCAGATCCCTCAGGCCCCGAGGTCAGGGTTTGAGGGATGAGACCAGGTGATAGTGGGGGAGGGGTTACTTCCTTTGTTACCTAGCAAGTAGGGCTATTTCCATCGGTATTTTAAATGTGGGGTCACAGATCTTTTGGGGAGGGTGTGCTTGGCAGGGGGCCTCTTGGAGCCAAAGGGATGTGGTGTGAGTTGCGATTGGCTGGCACTCACACCCCCACCCCTCACCCACATCCCAGATTCAAGTCAGGAAGGCAGGTTTTATTTCAGGGCCCTTTTCAAGATGCCCTGGCAGCAGATTTCTGCAGGATGAGGGGTAGCGGTGTGTAGGCAGTGAGGGGGAGGTTCCAGGGGCTGTCCCACAGCCTGTCTTTTCCAGGCTGGGCTCCATCTTCCAGTCCCAAAACCCTCCTTCACAGGGCCCAGAGGCTTGTGAGGAAGCCAGGTGGACCCAGCCTTAGAAGAGTGGGCATGGGGGGCCCCTGATATCTGGAGGGGGCGGGTTGGCCTCAGTCATCTTTGGAGCAGAAGGGCTGGGTCCTGGGGCCACAGACCACAAGGCTCAGCCTCCCTACCCTGCTCCCTGGGGTGCTGCTGTCTTGGAGAGCACAGCTCTGGTGAGACGGCCTGGGCAGGCCGAGGCTGAGAAACCAGGGAGGATAGAGGAGAAAAGGGCTTGGGCCCCCAGCCCCAGAAGATGCTGGACCCCAGGTGGGAGACCCAACAGTGGGTGCAGTTTCTCAGTAGGGCTGGAGCCAATGGTGGGGGTGGCCCCGGCAGGCCTGGCTCCTCACATCCCAGGGGTTGGCTTCTGATTTGGGGCTTGGGCTCCAGGCACTGGCTTCTCTTCTCTGTGTCCTTAGCATTTGAGAGAAGAGGCCAGGGGCCTTGTTCATGGATCCCTGGACCCAAGGCAGATGTCCAGGCTTTATCCTCCTGAGGATGAGGAGTCTGACCAGCCCAAATCTGCCCTGGCCGGCCTGACCGGGGCAAGGCAGTCCAAGAGAGTTCAGTGAGGACCAGCTAGGCTCTCCCAGGTGCAATGTGGGTGCAGGGCCCTCATGTCCCCCTACCCCTGCCTGTGATGGAGTGTTCTGAGGGGCTTTGGCATTTGCTGGAAGCACAGGGAGTTCCAAATGAGAGGGAGCTTCTGTGGCTTGAGAGCCTCTGGGGCCTTGGCTGCCAGAGCACGAGGCAGGCCAGGACCTGGAGAGCCCAGACCCTGTCTCCAGGAGGCCAGGAGGCCAGATGGGGGCCTTGCCTGAAAGACTGGTCCCCTTGATCGCTGGAGGCATGTGGGTGGCAACCAGGGCTGGGCAGGGCTTAGGGTGTGTGGGCCAAACCCCCCTGGGGTTGGCAAAGCCGCCTGTCAGGCCTCCTGGTGGGGGCCCCTGGACACAGGGAGCAGACCCTCTGCCTCATGGGGTAGGAGTGGCTGCCTCCTGTGTTCTCTGGATTTCTTCTCCCAACAACTACAACCCTGGACTTGCCTCCCCAGGCCTCTTGCCTGTAAATAGAAGCCCGCAAACTGTACAGATTTACAGAGGCATCGAGACTGGGCCCTGGGAGTTGCCATCTGAGAGCCGATGGCCCCAGCATCCCCCAGGTGCCTGCCTGGCACCACAGTGACCCTGGCCTCAGCGTGGCAAATGCATGTAAATATTTTTCGTAGGCAGCGTGGCTCCAGAGAGCCCCCTGAAGACAGTGTCCCTCCCTCCTGTGAGTCCTTTCTCCTGTACAGAACCTGCCTGGGGTGGGTGGGGGTCTGCCATTCCCTCCCCCAGGCCTTCCCTGCCCCTTCTCTCCCCTGTAACCTGTTTATTAACCATACCTGTCCTGAGTTCATGGCCAAAACCTTAAATAAGAAAAACAAAAGAAAAAGACAGTGGAAAAAAGAGACCAAGGCGCCTGCCCCACTGCGGGTACTCTCCTGTTCCAGCCTTGTGAAGGAACTGGTTTTGTTTTTGTTTTTTTTTTTTTTTTTTTTTTTTTGTTTGTTTGTTTTTTTAACACTTCCTGTGCTGTGCCCATTTATAAGAGGAAATAAAATTAAGCTGAAATG', 'proteinID': 'ENSP00000338346', 'strand': '-', 'cdnaCodingEnd': 2648, 'start': 31342314, 'biotype': 'protein_coding', 'genomicCodingStart': 31346058, 'cdnaCodingStart': 1494, 'cdsLength': 1154, 'id': 'ENST00000336798', 'chromosome': '1', 'proteinSequence': 'MAIAYLGSSCPSQPPSSLALSLSPTPSDFEQESGIETAMRFSPDVALAVSTTPAVLPTTNIQPVGTPFEELPSERPTLEPATSPLVVTEVPEEPSQRATTVSTTMATTAATSTGDPTVATVPATVATATPSTPAAPPFTATTAVIRTTGVRRLLPLPLTTVATARATTPEAPSPPTTAAVLDTEAPTPRLVSTATSRPRALPRPATTQEPDIPERSTLPLGTTAPGPTEVAQTPTPETFLTTIRDEPEVPVSGGPSGDFELPEEETTQPDTANEVVAVGGAAAKASSPPGTLPKGARPGPGLLDNAIDSGSSAAQLPQKSILERKEVLVAVIVGGVVGALFAAFLVTLLIYRMKKKDEGSYTLEEPKQASVTYQKPDKQEEFYA'}, {'status': 'KNOWN', 'xrefs': [{'dbDisplayName': 'Ensembl gene', 'id': 'ENSG00000162512', 'dbName': 'ensembl_gene'}, {'dbDisplayName': 'Vega gene', 'id': 'SDC3', 'dbName': 'vega_gene'}, {'dbDisplayName': 'Ensembl transcript', 'id': 'ENST00000339394', 'dbName': 'ensembl_transcript'}, {'dbDisplayName': 'Ensembl protein', 'id': 'ENSP00000344468', 'dbName': 'ensembl_protein'}, {'dbDisplayName': 'InterPro', 'id': 'IPR003585', 'dbName': 'interpro'}, {'dbDisplayName': 'InterPro', 'id': 'IPR027789', 'dbName': 'interpro'}, {'dbDisplayName': 'CCDS', 'id': 'CCDS30661.1', 'dbName': 'ccds'}, {'dbDisplayName': 'CCDS', 'id': 'CCDS30661', 'dbName': 'ccds'}, {'dbDisplayName': 'UniProtKB/Swiss-Prot', 'id': 'O75056', 'dbName': 'uniprotkb/swissprot'}, {'dbDisplayName': 'RefSeq peptide', 'id': 'NP_055469.3', 'dbName': 'refseq_peptide'}, {'dbDisplayName': 'RefSeq peptide', 'id': 'NP_055469', 'dbName': 'refseq_peptide'}, {'dbDisplayName': 'RefSeq mRNA', 'id': 'NM_014654.3', 'dbName': 'refseq_mrna'}, {'dbDisplayName': 'RefSeq mRNA', 'id': 'NM_014654', 'dbName': 'refseq_mrna'}, {'dbDisplayName': 'Vega transcript', 'id': 'OTTHUMT00000102017', 'dbName': 'vega_transcript'}, {'dbDisplayName': 'Vega transcript', 'id': 'SDC3-002', 'dbName': 'vega_transcript'}, {'dbDisplayName': 'UCSC Stable ID', 'id': 'uc001bse.2', 'dbName': 'ucsc_stable_id'}, {'dbDisplayName': 'UCSC Stable ID', 'id': 'uc001bse', 'dbName': 'ucsc_stable_id'}, {'dbDisplayName': 'Human Protein Atlas', 'id': 'CAB025786', 'dbName': 'human_protein_atlas'}, {'dbDisplayName': 'Human Protein Atlas', 'id': 'CAB025786', 'dbName': 'human_protein_atlas'}, {'dbDisplayName': 'Human Protein Atlas', 'id': 'HPA017087', 'dbName': 'human_protein_atlas'}, {'dbDisplayName': 'Human Protein Atlas', 'id': 'HPA017087', 'dbName': 'human_protein_atlas'}, {'dbDisplayName': 'Human Protein Atlas', 'id': 'HPA048085', 'dbName': 'human_protein_atlas'}, {'dbDisplayName': 'European Nucleotide Archive', 'id': 'AB007937', 'dbName': 'european_nucleotide_archive'}, {'dbDisplayName': 'European Nucleotide Archive', 'id': 'AF248634', 'dbName': 'european_nucleotide_archive'}, {'dbDisplayName': 'European Nucleotide Archive', 'id': 'AL445235', 'dbName': 'european_nucleotide_archive'}, {'dbDisplayName': 'European Nucleotide Archive', 'id': 'BC013974', 'dbName': 'european_nucleotide_archive'}, {'dbDisplayName': 'GO', 'id': 'GO:0001523', 'dbName': 'go'}, {'dbDisplayName': 'GO', 'id': 'GO:0005796', 'dbName': 'go'}, {'dbDisplayName': 'GO', 'id': 'GO:0005886', 'dbName': 'go'}, {'dbDisplayName': 'GO', 'id': 'GO:0005975', 'dbName': 'go'}, {'dbDisplayName': 'GO', 'id': 'GO:0006024', 'dbName': 'go'}, {'dbDisplayName': 'GO', 'id': 'GO:0006027', 'dbName': 'go'}, {'dbDisplayName': 'GO', 'id': 'GO:0007603', 'dbName': 'go'}, {'dbDisplayName': 'GO', 'id': 'GO:0009405', 'dbName': 'go'}, {'dbDisplayName': 'GO', 'id': 'GO:0016020', 'dbName': 'go'}, {'dbDisplayName': 'GO', 'id': 'GO:0016021', 'dbName': 'go'}, {'dbDisplayName': 'GO', 'id': 'GO:0030198', 'dbName': 'go'}, {'dbDisplayName': 'GO', 'id': 'GO:0030203', 'dbName': 'go'}, {'dbDisplayName': 'GO', 'id': 'GO:0030204', 'dbName': 'go'}, {'dbDisplayName': 'GO', 'id': 'GO:0043202', 'dbName': 'go'}, {'dbDisplayName': 'GO', 'id': 'GO:0044281', 'dbName': 'go'}, {'dbDisplayName': 'HGNC transcript name', 'id': 'SDC3-002', 'dbName': 'hgnc_transcript_name'}, {'dbDisplayName': 'Vega translation', 'id': '139895', 'dbName': 'vega_translation'}, {'dbDisplayName': 'Vega translation', 'id': 'OTTHUMP00000040577', 'dbName': 'vega_translation'}, {'dbDisplayName': 'GOSlim GOA', 'id': 'GO:0005575', 'dbName': 'goslim_goa'}, {'dbDisplayName': 'GOSlim GOA', 'id': 'GO:0005622', 'dbName': 'goslim_goa'}, {'dbDisplayName': 'GOSlim GOA', 'id': 'GO:0005623', 'dbName': 'goslim_goa'}, {'dbDisplayName': 'GOSlim GOA', 'id': 'GO:0005737', 'dbName': 'goslim_goa'}, {'dbDisplayName': 'GOSlim GOA', 'id': 'GO:0005764', 'dbName': 'goslim_goa'}, {'dbDisplayName': 'GOSlim GOA', 'id': 'GO:0005773', 'dbName': 'goslim_goa'}, {'dbDisplayName': 'GOSlim GOA', 'id': 'GO:0005794', 'dbName': 'goslim_goa'}, {'dbDisplayName': 'GOSlim GOA', 'id': 'GO:0005886', 'dbName': 'goslim_goa'}, {'dbDisplayName': 'GOSlim GOA', 'id': 'GO:0005975', 'dbName': 'goslim_goa'}, {'dbDisplayName': 'GOSlim GOA', 'id': 'GO:0006629', 'dbName': 'goslim_goa'}, {'dbDisplayName': 'GOSlim GOA', 'id': 'GO:0006790', 'dbName': 'goslim_goa'}, {'dbDisplayName': 'GOSlim GOA', 'id': 'GO:0007165', 'dbName': 'goslim_goa'}, {'dbDisplayName': 'GOSlim GOA', 'id': 'GO:0008150', 'dbName': 'goslim_goa'}, {'dbDisplayName': 'GOSlim GOA', 'id': 'GO:0009056', 'dbName': 'goslim_goa'}, {'dbDisplayName': 'GOSlim GOA', 'id': 'GO:0009058', 'dbName': 'goslim_goa'}, {'dbDisplayName': 'GOSlim GOA', 'id': 'GO:0030198', 'dbName': 'goslim_goa'}, {'dbDisplayName': 'GOSlim GOA', 'id': 'GO:0043226', 'dbName': 'goslim_goa'}, {'dbDisplayName': 'GOSlim GOA', 'id': 'GO:0044281', 'dbName': 'goslim_goa'}, {'dbDisplayName': 'INSDC protein ID', 'id': 'AAK39969.1', 'dbName': 'insdc_protein_id'}, {'dbDisplayName': 'INSDC protein ID', 'id': 'AAK39969', 'dbName': 'insdc_protein_id'}, {'dbDisplayName': 'INSDC protein ID', 'id': 'BAA32313.2', 'dbName': 'insdc_protein_id'}, {'dbDisplayName': 'INSDC protein ID', 'id': 'BAA32313', 'dbName': 'insdc_protein_id'}, {'dbDisplayName': 'INSDC protein ID', 'id': 'CAI22245.1', 'dbName': 'insdc_protein_id'}, {'dbDisplayName': 'INSDC protein ID', 'id': 'CAI22245', 'dbName': 'insdc_protein_id'}, {'dbDisplayName': 'INSDC protein ID', 'id': 'CAI22250.1', 'dbName': 'insdc_protein_id'}, {'dbDisplayName': 'INSDC protein ID', 'id': 'CAI22250', 'dbName': 'insdc_protein_id'}, {'dbDisplayName': 'Havana translation', 'id': 'OTTHUMP00000040577', 'dbName': 'havana_translation'}, {'dbDisplayName': 'Havana transcript', 'id': 'OTTHUMT00000102017', 'dbName': 'havana_transcript'}, {'dbDisplayName': 'UniParc', 'id': 'UPI000045619B', 'dbName': 'uniparc'}, {'dbDisplayName': 'U133_X3P', 'id': 'Hs2.158287.2.S1_3p_s_at', 'dbName': 'u133_x3p'}, {'dbDisplayName': 'PrimeView', 'id': '11739276_at', 'dbName': 'primeview'}, {'dbDisplayName': 'HG-U133_Plus_2', 'id': '1554864_a_at', 'dbName': 'hg_u133_plus_2'}, {'dbDisplayName': 'UniProtKB ACC', 'id': 'O75056', 'dbName': 'uniprotkb_acc'}, {'dbDisplayName': 'UniProtKB ID', 'id': 'SDC3_HUMAN', 'dbName': 'uniprotkb_id'}], 'end': 31381608, 'name': 'SDC3-002', 'exons': [{'exonNumber': 1, 'end': 31381608, 'genomicCodingEnd': 31381433, 'sequence': 'CCCCGCGGCGCGCCCCGCCAGCAGCAGCAGCAGCAGCGGTGGCAGGAGCAGCCCGCGGGCCCCGGGCCCGGCCGCGGCCCCGGCCCCGGCGCCGGCCCCGTGGGCGGCCCCGGCACGGTGCGGCGGCCCCGGCTTCATGGCGGCGGCGCGGGCGCGGGCGGCGGGCGGCGGGCGGGCGCCTTTGTTCCCGAGGCGCGGCGCGCGGGGCGGCTGCTTGGCGGCGGCGCGGCCCGGCGGCTGGACCGACGCGCTCTAGGCTCGCGGGCTCCCGGCTCGGCCGCCCGGCTCCGCCTCGCAGCTCCGCGCCCACAGC', 'cdsEnd': 138, 'cdnaCodingEnd': 313, 'start': 31381296, 'phase': 0, 'strand': '-', 'genomicCodingStart': 31381296, 'cdnaCodingStart': 176, 'cdsStart': 1, 'id': 'ENSE00001461463', 'chromosome': '1'}, {'exonNumber': 2, 'end': 31351587, 'genomicCodingEnd': 31351587, 'sequence': 'AGCCCGAGCCCGACCCCGAGTAGAGGTCATCCAGTTCATCATCGGGAAAGGAGTCATCATCCCCAGAGCCCTCCAGGTCCACGGGTCTCTCGAAGTTCTCACTGCGCCAGCGCTGGGC', 'cdsEnd': 256, 'cdnaCodingEnd': 431, 'start': 31351470, 'phase': 0, 'strand': '-', 'genomicCodingStart': 31351470, 'cdnaCodingStart': 314, 'cdsStart': 139, 'id': 'ENSE00003606923', 'chromosome': '1'}, {'exonNumber': 3, 'end': 31350012, 'genomicCodingEnd': 31350012, 'sequence': 'CTGAGCCACCTCTGTGGGTCCAGGGGCAGTGGTCCCCAGGGGCAGGGTGCTCCTCTCAGGGATGTCAGGCTCCTGGGTGGTGGCCGGCCTGGGAAGGGCTCTTGGCCGGGAGGTAGCTGTGCTGACCAGCCTGGGTGTTGGGGCCTCGGTGTCCAAGACAGCCGCCGTGGTGGGCGGGGAGGGCGCCTCGGGGGTAGTGGCCCGTGCCGTAGCCACTGTGGTCAGTGGGAGAGGCAGAAGCCTCCGTACGCCAGTGGTCCTTATAACAGCAGTGGTGGCCGTAAAAGGGGGTGCTGCAGGGGTGCTGGGGGTGGCGGTGGCCACTGTGGCAGGCACTGTGGCCACAGTCGGGTCCCCTGTGCTTGTGGCAGCAGTGGTAGCCATGGTAGTGGAGACGGTGGTGGCTCTCTGGCTGGGCTCTTCCGGGACTTCTGTCACCACCAGGGGGCTGGTGGCTGGCTCCAGGGTGGGGCGCTCAGAGGGGAGCTCTTCAAATGGTGTGCCCACAGGCTGGATGTTCGTGGTGGGCAGCACCGCAGGTGTGGTGGACACCGCCAGGGCTACATCTGGGCTGAAGCGCATGGCTGTCTCAATGCCCGACTCCTGCTCGAAGT', 'cdsEnd': 870, 'cdnaCodingEnd': 1045, 'start': 31349399, 'phase': 2, 'strand': '-', 'genomicCodingStart': 31349399, 'cdnaCodingStart': 432, 'cdsStart': 257, 'id': 'ENSE00001399392', 'chromosome': '1'}, {'exonNumber': 4, 'end': 31347435, 'genomicCodingEnd': 31347435, 'sequence': 'CTACGAGCACCTCCTTCCGCTCCAGGATACTCTTCTGAGGCAGCTGAGCAGCTGAGCTGCCCGAGTCGATGGCATTGTCCAGGAGGCCAGGGCCCGGGCGGGCACCCTTGGGCAGTGTCCCAGGTGGAGATGATGCCTTGGCCGCAGCCCCTCCCACAGCTACCACCTCATTGGCTGTGTCTGGTTGTGTGGTCTCTTCTTCTGGCAGCTCGAAGTCTCCACTGGGCCCCCCACTCACCGGAACCTCTGGCTCATCCCGGATTGTGGTCAGGAAGGTCTCTGGAGTTGGGGT', 'cdsEnd': 1162, 'cdnaCodingEnd': 1337, 'start': 31347144, 'phase': 0, 'strand': '-', 'genomicCodingStart': 31347144, 'cdnaCodingStart': 1046, 'cdsStart': 871, 'id': 'ENSE00001065952', 'chromosome': '1'}, {'exonNumber': 5, 'end': 31346224, 'genomicCodingEnd': 31346224, 'sequence': 'GCTTGGGCTGGTGGGGCCAGGCTGGGGACTGGACAGCAGGGTGGTGTTGAGGCTGCAGGGAGGCACTGTGGCTCCACTAGGCATAGAACTCCTCCTGCTTGTCAGGCTTCTGGTATGTGACGCTCGCCTGCTTGGGTTCCTCCAGCGTGTAGCTGCCCTCATCCTTTTTCTTCATACGATAGATGAGCAGTGTGACCAAGAAGGCAGCAAAGAGGGCGCCCACCACCCCGCCCACAATCACAG', 'cdsEnd': 1329, 'cdnaCodingEnd': 1504, 'start': 31345982, 'phase': 2, 'strand': '-', 'genomicCodingStart': 31346058, 'cdnaCodingStart': 1338, 'cdsStart': 1163, 'id': 'ENSE00001952023', 'chromosome': '1'}], 'genomicCodingEnd': 31381433, 'cDnaSequence': 'GCTGTGGGCGCGGAGCTGCGAGGCGGAGCCGGGCGGCCGAGCCGGGAGCCCGCGAGCCTAGAGCGCGTCGGTCCAGCCGCCGGGCCGCGCCGCCGCCAAGCAGCCGCCCCGCGCGCCGCGCCTCGGGAACAAAGGCGCCCGCCCGCCGCCCGCCGCCCGCGCCCGCGCCGCCGCCATGAAGCCGGGGCCGCCGCACCGTGCCGGGGCCGCCCACGGGGCCGGCGCCGGGGCCGGGGCCGCGGCCGGGCCCGGGGCCCGCGGGCTGCTCCTGCCACCGCTGCTGCTGCTGCTGCTGGCGGGGCGCGCCGCGGGGGCCCAGCGCTGGCGCAGTGAGAACTTCGAGAGACCCGTGGACCTGGAGGGCTCTGGGGATGATGACTCCTTTCCCGATGATGAACTGGATGACCTCTACTCGGGGTCGGGCTCGGGCTACTTCGAGCAGGAGTCGGGCATTGAGACAGCCATGCGCTTCAGCCCAGATGTAGCCCTGGCGGTGTCCACCACACCTGCGGTGCTGCCCACCACGAACATCCAGCCTGTGGGCACACCATTTGAAGAGCTCCCCTCTGAGCGCCCCACCCTGGAGCCAGCCACCAGCCCCCTGGTGGTGACAGAAGTCCCGGAAGAGCCCAGCCAGAGAGCCACCACCGTCTCCACTACCATGGCTACCACTGCTGCCACAAGCACAGGGGACCCGACTGTGGCCACAGTGCCTGCCACAGTGGCCACCGCCACCCCCAGCACCCCTGCAGCACCCCCTTTTACGGCCACCACTGCTGTTATAAGGACCACTGGCGTACGGAGGCTTCTGCCTCTCCCACTGACCACAGTGGCTACGGCACGGGCCACTACCCCCGAGGCGCCCTCCCCGCCCACCACGGCGGCTGTCTTGGACACCGAGGCCCCAACACCCAGGCTGGTCAGCACAGCTACCTCCCGGCCAAGAGCCCTTCCCAGGCCGGCCACCACCCAGGAGCCTGACATCCCTGAGAGGAGCACCCTGCCCCTGGGGACCACTGCCCCTGGACCCACAGAGGTGGCTCAGACCCCAACTCCAGAGACCTTCCTGACCACAATCCGGGATGAGCCAGAGGTTCCGGTGAGTGGGGGGCCCAGTGGAGACTTCGAGCTGCCAGAAGAAGAGACCACACAACCAGACACAGCCAATGAGGTGGTAGCTGTGGGAGGGGCTGCGGCCAAGGCATCATCTCCACCTGGGACACTGCCCAAGGGTGCCCGCCCGGGCCCTGGCCTCCTGGACAATGCCATCGACTCGGGCAGCTCAGCTGCTCAGCTGCCTCAGAAGAGTATCCTGGAGCGGAAGGAGGTGCTCGTAGCTGTGATTGTGGGCGGGGTGGTGGGCGCCCTCTTTGCTGCCTTCTTGGTCACACTGCTCATCTATCGTATGAAGAAAAAGGATGAGGGCAGCTACACGCTGGAGGAACCCAAGCAGGCGAGCGTCACATACCAGAAGCCTGACAAGCAGGAGGAGTTCTATGCCTAGTGGAGCCACAGTGCCTCCCTGCAGCCTCAACACCACCCTGCTGTCCAGTCCCCAGCCTGGCCCCACCAGCCCAAGC', 'proteinID': 'ENSP00000344468', 'strand': '-', 'cdnaCodingEnd': 1504, 'start': 31345982, 'biotype': 'protein_coding', 'genomicCodingStart': 31346058, 'cdnaCodingStart': 176, 'cdsLength': 1328, 'annotationFlags': ['CCDS'], 'id': 'ENST00000339394', 'chromosome': '1', 'proteinSequence': 'MKPGPPHRAGAAHGAGAGAGAAAGPGARGLLLPPLLLLLLAGRAAGAQRWRSENFERPVDLEGSGDDDSFPDDELDDLYSGSGSGYFEQESGIETAMRFSPDVALAVSTTPAVLPTTNIQPVGTPFEELPSERPTLEPATSPLVVTEVPEEPSQRATTVSTTMATTAATSTGDPTVATVPATVATATPSTPAAPPFTATTAVIRTTGVRRLLPLPLTTVATARATTPEAPSPPTTAAVLDTEAPTPRLVSTATSRPRALPRPATTQEPDIPERSTLPLGTTAPGPTEVAQTPTPETFLTTIRDEPEVPVSGGPSGDFELPEEETTQPDTANEVVAVGGAAAKASSPPGTLPKGARPGPGLLDNAIDSGSSAAQLPQKSILERKEVLVAVIVGGVVGALFAAFLVTLLIYRMKKKDEGSYTLEEPKQASVTYQKPDKQEEFYA'}, {'status': 'KNOWN', 'xrefs': [{'dbDisplayName': 'Ensembl gene', 'id': 'ENSG00000162512', 'dbName': 'ensembl_gene'}, {'dbDisplayName': 'Vega gene', 'id': 'SDC3', 'dbName': 'vega_gene'}, {'dbDisplayName': 'Ensembl transcript', 'id': 'ENST00000471567', 'dbName': 'ensembl_transcript'}, {'dbDisplayName': 'Vega transcript', 'id': 'OTTHUMT00000102018', 'dbName': 'vega_transcript'}, {'dbDisplayName': 'Vega transcript', 'id': 'SDC3-003', 'dbName': 'vega_transcript'}, {'dbDisplayName': 'HGNC transcript name', 'id': 'SDC3-003', 'dbName': 'hgnc_transcript_name'}, {'dbDisplayName': 'Havana transcript', 'id': 'OTTHUMT00000102018', 'dbName': 'havana_transcript'}], 'end': 31354276, 'name': 'SDC3-003', 'exons': [{'exonNumber': 1, 'end': 31354276, 'genomicCodingEnd': 0, 'sequence': 'CTCACCAAGGCCCACAACACGGACCCACCGCCATGGCCACGTATGTTCCCTAAACACACATCGCTCCTAGAC', 'cdsEnd': 0, 'cdnaCodingEnd': 0, 'start': 31354205, 'phase': -1, 'strand': '-', 'genomicCodingStart': 0, 'cdnaCodingStart': 0, 'cdsStart': 0, 'id': 'ENSE00001816101', 'chromosome': '1'}, {'exonNumber': 2, 'end': 31351587, 'genomicCodingEnd': 0, 'sequence': 'AGCCCGAGCCCGACCCCGAGTAGAGGTCATCCAGTTCATCATCGGGAAAGGAGTCATCATCCCCAGAGCCCTCCAGGTCCACGGGTCTCTCGAAGTTCTCACTGCGCCAGCGCTGGGC', 'cdsEnd': 0, 'cdnaCodingEnd': 0, 'start': 31351470, 'phase': -1, 'strand': '-', 'genomicCodingStart': 0, 'cdnaCodingStart': 0, 'cdsStart': 0, 'id': 'ENSE00003586093', 'chromosome': '1'}, {'exonNumber': 3, 'end': 31350012, 'genomicCodingEnd': 0, 'sequence': 'CTGTGGTCAGTGGGAGAGGCAGAAGCCTCCGTACGCCAGTGGTCCTTATAACAGCAGTGGTGGCCGTAAAAGGGGGTGCTGCAGGGGTGCTGGGGGTGGCGGTGGCCACTGTGGCAGGCACTGTGGCCACAGTCGGGTCCCCTGTGCTTGTGGCAGCAGTGGTAGCCATGGTAGTGGAGACGGTGGTGGCTCTCTGGCTGGGCTCTTCCGGGACTTCTGTCACCACCAGGGGGCTGGTGGCTGGCTCCAGGGTGGGGCGCTCAGAGGGGAGCTCTTCAAATGGTGTGCCCACAGGCTGGATGTTCGTGGTGGGCAGCACCGCAGGTGTGGTGGACACCGCCAGGGCTACATCTGGGCTGAAGCGCATGGCTGTCTCAATGCCCGACTCCTGCTCGAAGT', 'cdsEnd': 0, 'cdnaCodingEnd': 0, 'start': 31349614, 'phase': -1, 'strand': '-', 'genomicCodingStart': 0, 'cdnaCodingStart': 0, 'cdsStart': 0, 'id': 'ENSE00001662868', 'chromosome': '1'}], 'genomicCodingEnd': 0, 'cDnaSequence': 'GTCTAGGAGCGATGTGTGTTTAGGGAACATACGTGGCCATGGCGGTGGGTCCGTGTTGTGGGCCTTGGTGAGGCCCAGCGCTGGCGCAGTGAGAACTTCGAGAGACCCGTGGACCTGGAGGGCTCTGGGGATGATGACTCCTTTCCCGATGATGAACTGGATGACCTCTACTCGGGGTCGGGCTCGGGCTACTTCGAGCAGGAGTCGGGCATTGAGACAGCCATGCGCTTCAGCCCAGATGTAGCCCTGGCGGTGTCCACCACACCTGCGGTGCTGCCCACCACGAACATCCAGCCTGTGGGCACACCATTTGAAGAGCTCCCCTCTGAGCGCCCCACCCTGGAGCCAGCCACCAGCCCCCTGGTGGTGACAGAAGTCCCGGAAGAGCCCAGCCAGAGAGCCACCACCGTCTCCACTACCATGGCTACCACTGCTGCCACAAGCACAGGGGACCCGACTGTGGCCACAGTGCCTGCCACAGTGGCCACCGCCACCCCCAGCACCCCTGCAGCACCCCCTTTTACGGCCACCACTGCTGTTATAAGGACCACTGGCGTACGGAGGCTTCTGCCTCTCCCACTGACCACAG', 'strand': '-', 'cdnaCodingEnd': 0, 'start': 31349614, 'biotype': 'processed_transcript', 'genomicCodingStart': 0, 'cdnaCodingStart': 0, 'cdsLength': 0, 'id': 'ENST00000471567', 'chromosome': '1'}, {'status': 'KNOWN', 'xrefs': [{'dbDisplayName': 'Ensembl gene', 'id': 'ENSG00000162512', 'dbName': 'ensembl_gene'}, {'dbDisplayName': 'Vega gene', 'id': 'SDC3', 'dbName': 'vega_gene'}, {'dbDisplayName': 'Ensembl transcript', 'id': 'ENST00000487984', 'dbName': 'ensembl_transcript'}, {'dbDisplayName': 'Vega transcript', 'id': 'OTTHUMT00000102019', 'dbName': 'vega_transcript'}, {'dbDisplayName': 'Vega transcript', 'id': 'SDC3-004', 'dbName': 'vega_transcript'}, {'dbDisplayName': 'HGNC transcript name', 'id': 'SDC3-004', 'dbName': 'hgnc_transcript_name'}, {'dbDisplayName': 'Havana transcript', 'id': 'OTTHUMT00000102019', 'dbName': 'havana_transcript'}], 'end': 31353616, 'name': 'SDC3-004', 'exons': [{'exonNumber': 1, 'end': 31353616, 'genomicCodingEnd': 0, 'sequence': 'CTGGGATGCTCAGCGGGAACTTAATGCGAGGACACCTGGGACCTGCAGGCATGGGCGCTGGGACTCATGAGGCCCTCTCAGGAACACTACAGAGGGGGTGCTGGTAGCTGCAACTCCCAGAGGGGACAGAGAAATAGGGGTTGGGGAACGGAGCCTGGGAGGCAGCAG', 'cdsEnd': 0, 'cdnaCodingEnd': 0, 'start': 31353449, 'phase': -1, 'strand': '-', 'genomicCodingStart': 0, 'cdnaCodingStart': 0, 'cdsStart': 0, 'id': 'ENSE00001834250', 'chromosome': '1'}, {'exonNumber': 2, 'end': 31352861, 'genomicCodingEnd': 0, 'sequence': 'CTAAAAGCAGCCACAGAGGGCTCAGCGTGTCAGCATGC', 'cdsEnd': 0, 'cdnaCodingEnd': 0, 'start': 31352824, 'phase': -1, 'strand': '-', 'genomicCodingStart': 0, 'cdnaCodingStart': 0, 'cdsStart': 0, 'id': 'ENSE00001821204', 'chromosome': '1'}, {'exonNumber': 3, 'end': 31351859, 'genomicCodingEnd': 0, 'sequence': 'CTGGGGTCCCATCCCAGAAGGCTTTCAGTGTCTGGCTGATGACTTTCTCTTAGAAACTGGTCATTTTTCATCTTGACTGCACAT', 'cdsEnd': 0, 'cdnaCodingEnd': 0, 'start': 31351776, 'phase': -1, 'strand': '-', 'genomicCodingStart': 0, 'cdnaCodingStart': 0, 'cdsStart': 0, 'id': 'ENSE00001827808', 'chromosome': '1'}, {'exonNumber': 4, 'end': 31351587, 'genomicCodingEnd': 0, 'sequence': 'TCATCATCCCCAGAGCCCTCCAGGTCCACGGGTCTCTCGAAGTTCTCACTGCGCCAGCGCTGGGC', 'cdsEnd': 0, 'cdnaCodingEnd': 0, 'start': 31351523, 'phase': -1, 'strand': '-', 'genomicCodingStart': 0, 'cdnaCodingStart': 0, 'cdsStart': 0, 'id': 'ENSE00001905973', 'chromosome': '1'}], 'genomicCodingEnd': 0, 'cDnaSequence': 'CTGCTGCCTCCCAGGCTCCGTTCCCCAACCCCTATTTCTCTGTCCCCTCTGGGAGTTGCAGCTACCAGCACCCCCTCTGTAGTGTTCCTGAGAGGGCCTCATGAGTCCCAGCGCCCATGCCTGCAGGTCCCAGGTGTCCTCGCATTAAGTTCCCGCTGAGCATCCCAGGCATGCTGACACGCTGAGCCCTCTGTGGCTGCTTTTAGATGTGCAGTCAAGATGAAAAATGACCAGTTTCTAAGAGAAAGTCATCAGCCAGACACTGAAAGCCTTCTGGGATGGGACCCCAGGCCCAGCGCTGGCGCAGTGAGAACTTCGAGAGACCCGTGGACCTGGAGGGCTCTGGGGATGATGA', 'strand': '-', 'cdnaCodingEnd': 0, 'start': 31351523, 'biotype': 'processed_transcript', 'genomicCodingStart': 0, 'cdnaCodingStart': 0, 'cdsLength': 0, 'id': 'ENST00000487984', 'chromosome': '1'}], 'id': 'ENSG00000162512', 'chromosome': '1', 'description': 'syndecan 3 [Source:HGNC Symbol;Acc:HGNC:10660]'}
```
# genome_info

General genome info.

```
{
  "properties": {
    "chromosomes": {
      "items": [
        {
          "properties": {
            "cytobands": {
              "items": [
                {
                  "properties": {
                    "end": {
                      "type": "integer"
                    }, 
                    "name": {
                      "type": "string"
                    }, 
                    "stain": {
                      "type": "string"
                    }, 
                    "start": {
                      "type": "integer"
                    }
                  }, 
                  "type": "object"
                }
              ], 
              "type": "array"
            }, 
            "end": {
              "type": "integer"
            }, 
            "isCircular": {
              "type": "integer"
            }, 
            "name": {
              "type": "string"
            }, 
            "size": {
              "type": "integer"
            }, 
            "start": {
              "type": "integer"
            }
          }, 
          "type": "object"
        }
      ], 
      "type": "array"
    }, 
    "species": {
      "type": "string"
    }, 
    "supercontigs": {
      "items": [
        {
          "properties": {
            "cytobands": {
              "items": [
                {
                  "properties": {
                    "end": {
                      "type": "integer"
                    }, 
                    "name": {
                      "type": "string"
                    }, 
                    "stain": {
                      "type": "string"
                    }, 
                    "start": {
                      "type": "integer"
                    }
                  }, 
                  "type": "object"
                }
              ], 
              "type": "array"
            }, 
            "end": {
              "type": "integer"
            }, 
            "isCircular": {
              "type": "integer"
            }, 
            "name": {
              "type": "string"
            }, 
            "size": {
              "type": "integer"
            }, 
            "start": {
              "type": "integer"
            }
          }, 
          "type": "object"
        }
      ], 
      "type": "array"
    }
  }, 
  "type": "object"
}
```

Please, find below an example of a document stored in the gene collection. Tip: you can copy-paste the code below into a json editor to improve visualization (e.g. http://jsoneditoronline.org/):

```
{'supercontigs': [{'end': 67740324, 'name': 'HSCHR13_CTG1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 67740324, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 67740324}, {'end': 163231, 'name': 'HSCHR10_CTG9', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 163231, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 163231}, {'end': 432327, 'name': 'HSCHR1_CTG14', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 432327, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 432327}, {'end': 9412842, 'name': 'HSCHR17_CTG3_1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 9412842, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 9412842}, {'end': 15894584, 'name': 'HSCHR19_CTG3', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 15894584, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 15894584}, {'end': 41001, 'name': 'GL000206.1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 41001, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 41001}, {'end': 81310, 'name': 'GL000204.1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 81310, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 81310}, {'end': 38154, 'name': 'GL000246.1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 38154, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 38154}, {'end': 4867933, 'name': 'HSCHRY_CTG11', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 4867933, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 4867933}, {'end': 3818133, 'name': 'HSCHR9_CTG37', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 3818133, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 3818133}, {'end': 595518, 'name': 'HSCHR9_CTG15', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 595518, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 595518}, {'end': 2212114, 'name': 'HSCHR15_CTG1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 2212114, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 2212114}, {'end': 66393, 'name': 'HSCHRY_CTG12', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 66393, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 66393}, {'end': 131056, 'name': 'HSCHR21_CTG1045', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 131056, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 131056}, {'end': 36556, 'name': 'HSCHRX_CTG4', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 36556, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 36556}, {'end': 1413146, 'name': 'HSCHR4_CTG1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 1413146, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 1413146}, {'end': 731068, 'name': 'HSCHR2_CTG7_1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 731068, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 731068}, {'end': 38914, 'name': 'GL000196.1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 38914, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 38914}, {'end': 16558170, 'name': 'HSCHR1_CTG8', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 16558170, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 16558170}, {'end': 186861, 'name': 'GL000222.1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 186861, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 186861}, {'end': 17486919, 'name': 'HSCHR15_CTG10', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 17486919, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 17486919}, {'end': 471702, 'name': 'HSCHR9_CTG27', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 471702, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 471702}, {'end': 5474738, 'name': 'HSCHRX_CTG15', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 5474738, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 5474738}, {'end': 62237592, 'name': 'HSCHR9_CTG35', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 62237592, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 62237592}, {'end': 1436161, 'name': 'HSCHR17_CTG9', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 1436161, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 1436161}, {'end': 714667, 'name': 'HSCHR2_CTG7', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 714667, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 714667}, {'end': 66110270, 'name': 'HSCHR3_CTG1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 66110270, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 66110270}, {'end': 547496, 'name': 'GL000192.1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 547496, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 547496}, {'end': 3661581, 'name': 'HSCHR22_CTG3', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 3661581, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 3661581}, {'end': 15400898, 'name': 'HSCHR18_CTG1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 15400898, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 15400898}, {'end': 4072029, 'name': 'HSCHR10_CTG5', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 4072029, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 4072029}, {'end': 38440852, 'name': 'HSCHR8_CTG6', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 38440852, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 38440852}, {'end': 7455758, 'name': 'HSCHR4_CTG6', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 7455758, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 7455758}, {'end': 90085, 'name': 'GL000198.1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 90085, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 90085}, {'end': 12094741, 'name': 'HSCHRX_CTG8', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 12094741, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 12094741}, {'end': 184355, 'name': 'HSCHR21_CTG1042', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 184355, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 184355}, {'end': 4567205, 'name': 'HSCHR8_CTG2', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 4567205, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 4567205}, {'end': 259514, 'name': 'HSCHR1_CTG32', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 259514, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 259514}, {'end': 754004, 'name': 'HSCHRX_CTG6', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 754004, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 754004}, {'end': 171176, 'name': 'HSCHR4_CTG8', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 171176, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 171176}, {'end': 6178498, 'name': 'HSCHRX_CTG16', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 6178498, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 6178498}, {'end': 19913, 'name': 'GL000229.1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 19913, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 19913}, {'end': 57411349, 'name': 'HSCHR1_CTG31', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 57411349, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 57411349}, {'end': 398739, 'name': 'HSCHR1_CTG12', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 398739, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 398739}, {'end': 347932, 'name': 'HSCHR1_CTG21', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 347932, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 347932}, {'end': 128374, 'name': 'GL000227.1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 128374, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 128374}, {'end': 4758029, 'name': 'HSCHR7_CTG7', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 4758029, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 4758029}, {'end': 4262, 'name': 'GL000207.1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 4262, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 4262}, {'end': 224781, 'name': 'HSCHR1_CTG19', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 224781, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 224781}, {'end': 161802, 'name': 'GL000220.1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 161802, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 161802}, {'end': 77412220, 'name': 'HSCHR7_CTG4_4', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 77412220, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 77412220}, {'end': 209483, 'name': 'HSCHR21_CTG1044', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 209483, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 209483}, {'end': 126477, 'name': 'HSCHR1_CTG17', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 126477, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 126477}, {'end': 36813976, 'name': 'HSCHRX_CTG12', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 36813976, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 36813976}, {'end': 2371741, 'name': 'HSCHRX_CTG10', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 2371741, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 2371741}, {'end': 157546, 'name': 'HSCHR9_CTG18', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 157546, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 157546}, {'end': 401038, 'name': 'HSCHR9_CTG3', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 401038, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 401038}, {'end': 7286004, 'name': 'HSCHR19_CTG1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 7286004, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 7286004}, {'end': 179693, 'name': 'GL000224.1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 179693, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 179693}, {'end': 256182, 'name': 'HSCHR7_CTG4_2', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 256182, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 256182}, {'end': 1821999, 'name': 'HSCHR13_CTG3', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 1821999, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 1821999}, {'end': 41933, 'name': 'GL000240.1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 41933, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 41933}, {'end': 503352, 'name': 'HSCHR11_CTG3', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 503352, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 503352}, {'end': 276367, 'name': 'HSCHRY_CTG8', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 276367, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 276367}, {'end': 39939, 'name': 'GL000238.1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 39939, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 39939}, {'end': 13107153, 'name': 'HSCHR12_CTG4', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 13107153, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 13107153}, {'end': 1291194, 'name': 'HSCHR19_CTG2', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 1291194, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 1291194}, {'end': 164239, 'name': 'GL000213.1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 164239, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 164239}, {'end': 27616818, 'name': 'HSCHR12_CTG2', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 27616818, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 27616818}, {'end': 39439245, 'name': 'HSCHR2_CTG9', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 39439245, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 39439245}, {'end': 40531, 'name': 'GL000234.1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 40531, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 40531}, {'end': 5748237, 'name': 'HSCHR2_CTG12_1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 5748237, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 5748237}, {'end': 211173, 'name': 'GL000225.1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 211173, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 211173}, {'end': 50360631, 'name': 'HSCHR7_CTG1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 50360631, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 50360631}, {'end': 871434, 'name': 'HSCHR8_CTG9', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 871434, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 871434}, {'end': 34821, 'name': 'HSCHRX_CTG1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 34821, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 34821}, {'end': 25716533, 'name': 'HSCHR5_CTG5', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 25716533, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 25716533}, {'end': 36422, 'name': 'GL000247.1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 36422, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 36422}, {'end': 34474, 'name': 'GL000235.1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 34474, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 34474}, {'end': 75224524, 'name': 'HSCHR6_CTG5', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 75224524, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 75224524}, {'end': 46395641, 'name': 'HSCHR5_CTG1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 46395641, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 46395641}, {'end': 129889, 'name': 'HSCHR21_CTG1043', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 129889, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 129889}, {'end': 3353625, 'name': 'HSCHR1_CTG26', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 3353625, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 3353625}, {'end': 952205, 'name': 'HSCHR10_CTG7', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 952205, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 952205}, {'end': 191469, 'name': 'GL000194.1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 191469, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 191469}, {'end': 2104828, 'name': 'HSCHR15_CTG9', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 2104828, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 2104828}, {'end': 376183, 'name': 'HSCHR9_CTG28', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 376183, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 376183}, {'end': 71516776, 'name': 'HSCHR12_CTG2_1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 71516776, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 71516776}, {'end': 98295, 'name': 'HSCHRY_CTG11_1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 98295, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 98295}, {'end': 161147, 'name': 'GL000218.1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 161147, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 161147}, {'end': 14971680, 'name': 'HSCHRX_CTG11_1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 14971680, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 14971680}, {'end': 829789, 'name': 'HSCHR22_CTG8', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 829789, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 829789}, {'end': 234339, 'name': 'HSCHR20_CTG1_1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 234339, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 234339}, {'end': 21169982, 'name': 'HSCHR17_CTG2', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 21169982, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 21169982}, {'end': 180455, 'name': 'GL000223.1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 180455, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 180455}, {'end': 5594590, 'name': 'HSCHR15_CTG4', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 5594590, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 5594590}, {'end': 27386, 'name': 'GL000231.1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 27386, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 27386}, {'end': 952154, 'name': 'HSCHR2_CTG15', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 952154, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 952154}, {'end': 1112651, 'name': 'HSCHR16_CTG3', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 1112651, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 1112651}, {'end': 31697033, 'name': 'HSCHR8_CTG3', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 31697033, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 31697033}, {'end': 155397, 'name': 'GL000221.1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 155397, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 155397}, {'end': 3915179, 'name': 'HSCHR3_CTG3', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 3915179, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 3915179}, {'end': 1936434, 'name': 'HSCHR9_CTG39', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 1936434, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 1936434}, {'end': 159169, 'name': 'GL000209.1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 159169, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 159169}, {'end': 100537107, 'name': 'HSCHR3_CTG2_1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 100537107, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 100537107}, {'end': 281920, 'name': 'HSCHR21_CTG1047', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 281920, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 281920}, {'end': 174765, 'name': 'HSCHR9_CTG29', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 174765, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 174765}, {'end': 88289540, 'name': 'HSCHR14_CTG1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 88289540, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 88289540}, {'end': 43341, 'name': 'GL000243.1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 43341, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 43341}, {'end': 989829, 'name': 'HSCHR10_CTG10', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 989829, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 989829}, {'end': 86563, 'name': 'HSCHRX_CTG2', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 86563, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 86563}, {'end': 7129876, 'name': 'HSCHR12_CTG1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 7129876, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 7129876}, {'end': 172294, 'name': 'GL000216.1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 172294, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 172294}, {'end': 153649, 'name': 'HSCHR1_CTG2', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 153649, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 153649}, {'end': 681176, 'name': 'HSCHRX_CTG9', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 681176, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 681176}, {'end': 31409461, 'name': 'HSCHR20_CTG2', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 31409461, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 31409461}, {'end': 42425989, 'name': 'HSCHR1_CTG34', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 42425989, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 42425989}, {'end': 39401, 'name': 'HSCHRY_CTG10', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 39401, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 39401}, {'end': 33800377, 'name': 'HSCHR6_CTG3', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 33800377, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 33800377}, {'end': 169874, 'name': 'GL000199.1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 169874, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 169874}, {'end': 38502, 'name': 'GL000249.1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 38502, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 38502}, {'end': 174588, 'name': 'GL000205.1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 174588, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 174588}, {'end': 6136098, 'name': 'HSCHRX_CTG11', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 6136098, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 6136098}, {'end': 179198, 'name': 'GL000219.1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 179198, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 179198}, {'end': 490233, 'name': 'HSCHR21_CTG1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 490233, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 490233}, {'end': 58606137, 'name': 'HSCHR8_CTG7', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 58606137, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 58606137}, {'end': 37498, 'name': 'GL000203.1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 37498, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 37498}, {'end': 28617430, 'name': 'HSCHR21_CTG1_1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 28617430, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 28617430}, {'end': 58720166, 'name': 'HSCHR6_CTG1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 58720166, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 58720166}, {'end': 40103, 'name': 'GL000202.1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 40103, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 40103}, {'end': 6758678, 'name': 'HSCHR10_CTG13', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 6758678, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 6758678}, {'end': 1139474, 'name': 'HSCHR9_CTG21', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 1139474, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 1139474}, {'end': 178933, 'name': 'HSCHR9_CTG34', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 178933, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 178933}, {'end': 465318, 'name': 'HSCHR9_CTG14', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 465318, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 465318}, {'end': 25443670, 'name': 'HSCHR13_CTG2', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 25443670, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 25443670}, {'end': 68452323, 'name': 'HSCHR2_CTG6', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 68452323, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 68452323}, {'end': 34980018, 'name': 'HSCHRX_CTG7', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 34980018, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 34980018}, {'end': 29755346, 'name': 'HSCHR22_CTG4', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 29755346, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 29755346}, {'end': 158462, 'name': 'HSCHR9_CTG26', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 158462, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 158462}, {'end': 36651, 'name': 'GL000245.1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 36651, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 36651}, {'end': 5114336, 'name': 'HSCHR21_CTG2', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 5114336, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 5114336}, {'end': 78698, 'name': 'HSCHR1_CTG20', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 78698, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 78698}, {'end': 296626, 'name': 'HSCHR17_CTG1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 296626, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 296626}, {'end': 263307, 'name': 'HSCHR10_CTG8', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 263307, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 263307}, {'end': 3323900, 'name': 'HSCHR1_CTG3', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 3323900, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 3323900}, {'end': 24234584, 'name': 'HSCHR3_CTG2', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 24234584, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 24234584}, {'end': 31387201, 'name': 'HSCHR19_CTG3_1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 31387201, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 31387201}, {'end': 27775034, 'name': 'HSCHRX_CTG14', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 27775034, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 27775034}, {'end': 450681, 'name': 'HSCHR9_CTG20', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 450681, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 450681}, {'end': 44983201, 'name': 'HSCHR17_CTG4', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 44983201, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 44983201}, {'end': 596398, 'name': 'HSCHR17_CTG3', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 596398, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 596398}, {'end': 80121, 'name': 'HSCHRX_CTG5', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 80121, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 80121}, {'end': 42003582, 'name': 'HSCHR16_CTG3_1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 42003582, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 42003582}, {'end': 2114622, 'name': 'HSCHRX_CTG13', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 2114622, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 2114622}, {'end': 2380241, 'name': 'HSCHR2_CTG16', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 2380241, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 2380241}, {'end': 766173, 'name': 'HSCHRX_CTG3', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 766173, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 766173}, {'end': 499094, 'name': 'HSCHR9_CTG17', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 499094, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 499094}, {'end': 185320, 'name': 'HSCHR1_CTG27', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 185320, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 185320}, {'end': 41593379, 'name': 'HSCHR11_CTG4', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 41593379, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 41593379}, {'end': 90908613, 'name': 'HSCHR1_CTG11', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 90908613, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 90908613}, {'end': 1702151, 'name': 'HSCHR20_CTG5', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 1702151, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 1702151}, {'end': 647850, 'name': 'HSCHR22_CTG2', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 647850, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 647850}, {'end': 45941, 'name': 'GL000233.1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 45941, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 45941}, {'end': 1198162, 'name': 'HSCHR9_CTG8', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 1198162, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 1198162}, {'end': 79420533, 'name': 'HSCHR10_CTG11', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 79420533, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 79420533}, {'end': 15008, 'name': 'GL000226.1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 15008, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 15008}, {'end': 556644, 'name': 'HSCHR7_CTG4_3', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 556644, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 556644}, {'end': 187806, 'name': 'HSCHR9_CTG33', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 187806, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 187806}, {'end': 334079, 'name': 'HSCHR15_CTG2', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 334079, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 334079}, {'end': 426764, 'name': 'HSCHR1_CTG16', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 426764, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 426764}, {'end': 182411, 'name': 'HSCHR1_CTG36', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 182411, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 182411}, {'end': 43523, 'name': 'GL000242.1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 43523, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 43523}, {'end': 166566, 'name': 'GL000211.1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 166566, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 166566}, {'end': 7464649, 'name': 'HSCHR8_CTG1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 7464649, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 7464649}, {'end': 213955, 'name': 'HSCHR13_CTG4', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 213955, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 213955}, {'end': 4823389, 'name': 'HSCHR2_CTG5', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 4823389, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 4823389}, {'end': 39929, 'name': 'GL000244.1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 39929, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 39929}, {'end': 186858, 'name': 'GL000212.1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 186858, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 186858}, {'end': 9224644, 'name': 'HSCHR1_CTG5', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 9224644, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 9224644}, {'end': 43691, 'name': 'GL000230.1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 43691, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 43691}, {'end': 137718, 'name': 'GL000214.1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 137718, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 137718}, {'end': 3519312, 'name': 'HSCHR2_CTG1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 3519312, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 3519312}, {'end': 189789, 'name': 'GL000193.1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 189789, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 189789}, {'end': 41934, 'name': 'GL000236.1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 41934, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 41934}, {'end': 33824, 'name': 'GL000239.1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 33824, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 33824}, {'end': 1936505, 'name': 'HSCHR9_CTG10', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 1936505, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 1936505}, {'end': 464507, 'name': 'HSCHR9_CTG5', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 464507, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 464507}, {'end': 187035, 'name': 'GL000200.1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 187035, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 187035}, {'end': 7079216, 'name': 'HSCHR4_CTG8_1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 7079216, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 7079216}, {'end': 9041845, 'name': 'HSCHR4_CTG7', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 9041845, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 9041845}, {'end': 40652, 'name': 'GL000232.1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 40652, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 40652}, {'end': 549743, 'name': 'HSCHR9_CTG9', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 549743, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 549743}, {'end': 868660, 'name': 'HSCHR15_CTG3', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 868660, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 868660}, {'end': 11160936, 'name': 'HSCHR2_CTG4', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 11160936, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 11160936}, {'end': 47100945, 'name': 'HSCHR5_CTG2', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 47100945, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 47100945}, {'end': 172545, 'name': 'GL000215.1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 172545, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 172545}, {'end': 42152, 'name': 'GL000241.1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 42152, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 42152}, {'end': 813231, 'name': 'HSCHRY_CTG9', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 813231, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 813231}, {'end': 1855370, 'name': 'HSCHR16_CTG4', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 1855370, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 1855370}, {'end': 33963150, 'name': 'HSCHR16_CTG1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 33963150, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 33963150}, {'end': 1229783, 'name': 'HSCHR9_CTG30', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 1229783, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 1229783}, {'end': 26259569, 'name': 'HSCHR20_CTG1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 26259569, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 26259569}, {'end': 115591997, 'name': 'HSCHR4_CTG12', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 115591997, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 115591997}, {'end': 6265435, 'name': 'HSCHRY_CTG7', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 6265435, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 6265435}, {'end': 15638046, 'name': 'HSCHR4_CTG9', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 15638046, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 15638046}, {'end': 14783166, 'name': 'HSCHR2_CTG7_2', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 14783166, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 14783166}, {'end': 42230487, 'name': 'HSCHR5_CTG1_1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 42230487, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 42230487}, {'end': 39786, 'name': 'GL000248.1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 39786, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 39786}, {'end': 36148, 'name': 'GL000201.1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 36148, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 36148}, {'end': 39964796, 'name': 'HSCHR9_CTG1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 39964796, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 39964796}, {'end': 45867, 'name': 'GL000237.1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 45867, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 45867}, {'end': 25808112, 'name': 'HSCHR18_CTG2', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 25808112, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 25808112}, {'end': 38508932, 'name': 'HSCHR11_CTG8', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 38508932, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 38508932}, {'end': 7643700, 'name': 'HSCHR7_CTG4', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 7643700, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 7643700}, {'end': 129120, 'name': 'GL000228.1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 129120, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 129120}, {'end': 1034903, 'name': 'HSCHR12_CTG6', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 1034903, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 1034903}, {'end': 7320557, 'name': 'HSCHR4_CTG2', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 7320557, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 7320557}, {'end': 182896, 'name': 'GL000195.1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 182896, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 182896}, {'end': 53620202, 'name': 'HSCHR15_CTG8', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 53620202, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 53620202}, {'end': 369930, 'name': 'HSCHR13_CTG5', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 369930, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 369930}, {'end': 39094935, 'name': 'HSCHR10_CTG2', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 39094935, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 39094935}, {'end': 14866257, 'name': 'HSCHR7_CTG6', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 14866257, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 14866257}, {'end': 27682, 'name': 'GL000210.1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 27682, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 27682}, {'end': 50723853, 'name': 'HSCHR11_CTG1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 50723853, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 50723853}, {'end': 1291612, 'name': 'HSCHR8_CTG5_1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 1291612, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 1291612}, {'end': 10126369, 'name': 'HSCHR12_CTG5', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 10126369, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 10126369}, {'end': 84213159, 'name': 'HSCHR2_CTG12', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 84213159, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 84213159}, {'end': 92689, 'name': 'GL000208.1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 92689, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 92689}, {'end': 554624, 'name': 'HSCHRY_CTG10_1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 554624, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 554624}, {'end': 106433, 'name': 'GL000191.1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 106433, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 106433}, {'end': 10102850, 'name': 'HSCHRY_CTG10_2', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 10102850, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 10102850}, {'end': 2075804, 'name': 'HSCHR9_CTG38', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 2075804, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 2075804}, {'end': 172149, 'name': 'GL000217.1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 172149, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 172149}, {'end': 23002714, 'name': 'HSCHR4_CTG4', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 23002714, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 23002714}, {'end': 33548238, 'name': 'HSCHR18_CTG1_1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 33548238, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 33548238}, {'end': 375452, 'name': 'HSCHR9_CTG6', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 375452, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 375452}, {'end': 1439476, 'name': 'HSCHR2_CTG3', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 1439476, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 1439476}, {'end': 16301654, 'name': 'HSCHR5_CTG4', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 16301654, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 16301654}, {'end': 37175, 'name': 'GL000197.1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 37175, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 37175}, {'end': 257719, 'name': 'HSCHR1_CTG1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 257719, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 257719}, {'end': 997221, 'name': 'HSCHR4_CTG5', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 997221, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 997221}, {'end': 4833398, 'name': 'HSCHR6_MHC_MCF_CTG1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 4833398, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 4833398}, {'end': 590426, 'name': 'HSCHR4_1_CTG9', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 590426, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 590426}, {'end': 4611984, 'name': 'HSCHR6_MHC_QBL_CTG1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 4611984, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 4611984}, {'end': 4795371, 'name': 'HSCHR6_MHC_COX_CTG1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 4795371, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 4795371}, {'end': 4683263, 'name': 'HSCHR6_MHC_MANN_CTG1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 4683263, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 4683263}, {'end': 4622290, 'name': 'HSCHR6_MHC_APD_CTG1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 4622290, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 4622290}, {'end': 1680828, 'name': 'HSCHR17_1_CTG5', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 1680828, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 1680828}, {'end': 4610396, 'name': 'HSCHR6_MHC_DBB_CTG1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 4610396, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 4610396}, {'end': 4928567, 'name': 'HSCHR6_MHC_SSTO_CTG1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 4928567, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 4928567}, {'end': 16569, 'name': 'NC_012920', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 16569, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 16569}, {'end': 41001, 'name': 'HSCHR17_RANDOM_CTG4', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 41001, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 41001}, {'end': 81310, 'name': 'HSCHR17_RANDOM_CTG2', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 81310, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 81310}, {'end': 38154, 'name': 'HSCHRUN_RANDOM_CTG39', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 38154, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 38154}, {'end': 38914, 'name': 'HSCHR8_RANDOM_CTG1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 38914, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 38914}, {'end': 186861, 'name': 'HSCHRUN_RANDOM_CTG14', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 186861, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 186861}, {'end': 547496, 'name': 'HSCHR1_RANDOM_CTG12', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 547496, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 547496}, {'end': 90085, 'name': 'HSCHR9_RANDOM_CTG1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 90085, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 90085}, {'end': 19913, 'name': 'HSCHRUN_RANDOM_CTG22', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 19913, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 19913}, {'end': 128374, 'name': 'HSCHRUN_RANDOM_CTG20', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 128374, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 128374}, {'end': 4262, 'name': 'HSCHR18_RANDOM_CTG1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 4262, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 4262}, {'end': 161802, 'name': 'HSCHRUN_RANDOM_CTG11', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 161802, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 161802}, {'end': 179693, 'name': 'HSCHRUN_RANDOM_CTG16', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 179693, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 179693}, {'end': 41933, 'name': 'HSCHRUN_RANDOM_CTG33', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 41933, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 41933}, {'end': 39939, 'name': 'HSCHRUN_RANDOM_CTG31', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 39939, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 39939}, {'end': 164239, 'name': 'HSCHRUN_RANDOM_CTG3', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 164239, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 164239}, {'end': 40531, 'name': 'HSCHRUN_RANDOM_CTG27', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 40531, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 40531}, {'end': 211173, 'name': 'HSCHRUN_RANDOM_CTG17', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 211173, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 211173}, {'end': 36422, 'name': 'HSCHRUN_RANDOM_CTG40', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 36422, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 36422}, {'end': 34474, 'name': 'HSCHRUN_RANDOM_CTG28', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 34474, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 34474}, {'end': 191469, 'name': 'HSCHR4_RANDOM_CTG3', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 191469, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 191469}, {'end': 161147, 'name': 'HSCHRUN_RANDOM_CTG9', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 161147, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 161147}, {'end': 180455, 'name': 'HSCHRUN_RANDOM_CTG15', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 180455, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 180455}, {'end': 27386, 'name': 'HSCHRUN_RANDOM_CTG24', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 27386, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 27386}, {'end': 155397, 'name': 'HSCHRUN_RANDOM_CTG13', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 155397, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 155397}, {'end': 159169, 'name': 'HSCHR19_RANDOM_CTG2', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 159169, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 159169}, {'end': 43341, 'name': 'HSCHRUN_RANDOM_CTG36', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 43341, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 43341}, {'end': 172294, 'name': 'HSCHRUN_RANDOM_CTG6', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 172294, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 172294}, {'end': 169874, 'name': 'HSCHR9_RANDOM_CTG2', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 169874, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 169874}, {'end': 38502, 'name': 'HSCHRUN_RANDOM_CTG42', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 38502, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 38502}, {'end': 174588, 'name': 'HSCHR17_RANDOM_CTG3', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 174588, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 174588}, {'end': 179198, 'name': 'HSCHRUN_RANDOM_CTG10', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 179198, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 179198}, {'end': 37498, 'name': 'HSCHR17_RANDOM_CTG1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 37498, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 37498}, {'end': 40103, 'name': 'HSCHR11_RANDOM_CTG2', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 40103, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 40103}, {'end': 36651, 'name': 'HSCHRUN_RANDOM_CTG38', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 36651, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 36651}, {'end': 45941, 'name': 'HSCHRUN_RANDOM_CTG26', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 45941, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 45941}, {'end': 15008, 'name': 'HSCHRUN_RANDOM_CTG19', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 15008, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 15008}, {'end': 43523, 'name': 'HSCHRUN_RANDOM_CTG35', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 43523, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 43523}, {'end': 166566, 'name': 'HSCHRUN_RANDOM_CTG1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 166566, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 166566}, {'end': 39929, 'name': 'HSCHRUN_RANDOM_CTG37', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 39929, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 39929}, {'end': 186858, 'name': 'HSCHRUN_RANDOM_CTG2', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 186858, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 186858}, {'end': 43691, 'name': 'HSCHRUN_RANDOM_CTG23', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 43691, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 43691}, {'end': 137718, 'name': 'HSCHRUN_RANDOM_CTG4', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 137718, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 137718}, {'end': 189789, 'name': 'HSCHR4_RANDOM_CTG2', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 189789, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 189789}, {'end': 41934, 'name': 'HSCHRUN_RANDOM_CTG29', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 41934, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 41934}, {'end': 33824, 'name': 'HSCHRUN_RANDOM_CTG32', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 33824, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 33824}, {'end': 187035, 'name': 'HSCHR9_RANDOM_CTG4', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 187035, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 187035}, {'end': 40652, 'name': 'HSCHRUN_RANDOM_CTG25', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 40652, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 40652}, {'end': 172545, 'name': 'HSCHRUN_RANDOM_CTG5', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 172545, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 172545}, {'end': 42152, 'name': 'HSCHRUN_RANDOM_CTG34', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 42152, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 42152}, {'end': 39786, 'name': 'HSCHRUN_RANDOM_CTG41', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 39786, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 39786}, {'end': 36148, 'name': 'HSCHR9_RANDOM_CTG5', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 36148, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 36148}, {'end': 45867, 'name': 'HSCHRUN_RANDOM_CTG30', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 45867, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 45867}, {'end': 129120, 'name': 'HSCHRUN_RANDOM_CTG21', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 129120, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 129120}, {'end': 182896, 'name': 'HSCHR7_RANDOM_CTG1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 182896, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 182896}, {'end': 27682, 'name': 'HSCHR21_RANDOM_CTG9', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 27682, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 27682}, {'end': 92689, 'name': 'HSCHR19_RANDOM_CTG1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 92689, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 92689}, {'end': 106433, 'name': 'HSCHR1_RANDOM_CTG5', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 106433, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 106433}, {'end': 172149, 'name': 'HSCHRUN_RANDOM_CTG7', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 172149, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 172149}, {'end': 37175, 'name': 'HSCHR8_RANDOM_CTG4', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 37175, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 37175}, {'end': 119183, 'name': 'HSCHR7_1_CTG6', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 119183, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 119183}, {'end': 182439, 'name': 'HSCHR1_1_CTG31', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 182439, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 182439}, {'end': 309802, 'name': 'HSCHR10_1_CTG5', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 309802, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 309802}, {'end': 385657, 'name': 'HSCHR19_1_CTG3', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 385657, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 385657}, {'end': 63917, 'name': 'HSCHR21_1_CTG1_1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 63917, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 63917}, {'end': 162988, 'name': 'HSCHR9_1_CTG1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 162988, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 162988}, {'end': 110268, 'name': 'HSCHR1_2_CTG31', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 110268, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 110268}, {'end': 179254, 'name': 'HSCHR10_1_CTG2', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 179254, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 179254}, {'end': 71551, 'name': 'HSCHR9_1_CTG35', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 71551, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 71551}, {'end': 184319, 'name': 'HSCHR12_1_CTG5', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 184319, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 184319}, {'end': 96924, 'name': 'HSCHR22_1_CTG2', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 96924, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 96924}, {'end': 89672, 'name': 'HSCHR16_2_CTG3_1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 89672, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 89672}, {'end': 188024, 'name': 'HSCHR19_3_CTG3', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 188024, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 188024}, {'end': 104552, 'name': 'HSCHR18_1_CTG2', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 104552, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 104552}, {'end': 366579, 'name': 'HSCHR1_3_CTG31', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 366579, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 366579}, {'end': 123821, 'name': 'HSCHR2_1_CTG12', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 123821, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 123821}, {'end': 82728, 'name': 'HSCHR5_2_CTG1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 82728, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 82728}, {'end': 101241, 'name': 'HSCHR5_1_CTG2', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 101241, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 101241}, {'end': 180671, 'name': 'HSCHR3_1_CTG2_1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 180671, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 180671}, {'end': 138655, 'name': 'HSCHR12_2_CTG2_1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 138655, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 138655}, {'end': 388773, 'name': 'HSCHR15_1_CTG8', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 388773, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 388773}, {'end': 155864, 'name': 'HSCHR19_1_CTG3_1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 155864, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 155864}, {'end': 74652, 'name': 'HSCHR21_3_CTG1_1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 74652, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 74652}, {'end': 167950, 'name': 'HSCHR18_1_CTG2_1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 167950, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 167950}, {'end': 192462, 'name': 'HSCHR16_1_CTG3_1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 192462, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 192462}, {'end': 116690, 'name': 'HSCHR21_4_CTG1_1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 116690, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 116690}, {'end': 164536, 'name': 'HSCHR4_1_CTG12', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 164536, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 164536}, {'end': 124736, 'name': 'HSCHR6_1_CTG5', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 124736, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 124736}, {'end': 60032, 'name': 'HSCHR9_3_CTG35', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 60032, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 60032}, {'end': 159547, 'name': 'HSCHR18_2_CTG2_1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 159547, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 159547}, {'end': 169178, 'name': 'HSCHR12_1_CTG2_1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 169178, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 169178}, {'end': 154407, 'name': 'HSCHR11_1_CTG1_1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 154407, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 154407}, {'end': 171286, 'name': 'HSCHR9_2_CTG35', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 171286, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 171286}, {'end': 164789, 'name': 'HSCHR18_2_CTG1_1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 164789, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 164789}, {'end': 376187, 'name': 'HSCHR4_1_CTG6', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 376187, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 376187}, {'end': 173459, 'name': 'HSCHR5_1_CTG5', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 173459, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 173459}, {'end': 120804, 'name': 'HSCHR12_1_CTG2', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 120804, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 120804}, {'end': 143390, 'name': 'HSCHR2_1_CTG1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 143390, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 143390}, {'end': 128385, 'name': 'HSCHR20_1_CTG1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 128385, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 128385}, {'end': 133151, 'name': 'HSCHR17_1_CTG4', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 133151, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 133151}, {'end': 296527, 'name': 'HSCHR15_1_CTG4', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 296527, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 296527}, {'end': 198278, 'name': 'HSCHR18_2_CTG2', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 198278, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 198278}, {'end': 121345, 'name': 'HSCHR4_2_CTG9', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 121345, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 121345}, {'end': 223995, 'name': 'HSCHR17_2_CTG4', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 223995, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 223995}, {'end': 289831, 'name': 'HSCHR18_1_CTG1_1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 289831, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 289831}, {'end': 90219, 'name': 'HSCHR17_3_CTG4', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 90219, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 90219}, {'end': 201198, 'name': 'HSCHR21_2_CTG1_1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 201198, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 201198}, {'end': 226852, 'name': 'HSCHR5_3_CTG1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 226852, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 226852}, {'end': 1612928, 'name': 'HSCHR5_1_CTG1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 1612928, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 1612928}, {'end': 167313, 'name': 'HSCHR12_1_CTG1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 167313, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 167313}, {'end': 408271, 'name': 'HSCHR12_2_CTG2', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 408271, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 408271}, {'end': 987716, 'name': 'HSCHR19LRC_COX1_CTG1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 987716, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 987716}, {'end': 729519, 'name': 'HSCHR19LRC_COX2_CTG1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 729519, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 729519}, {'end': 1064303, 'name': 'HSCHR19LRC_LRC_I_CTG1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 1064303, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 1064303}, {'end': 1091840, 'name': 'HSCHR19LRC_LRC_J_CTG1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 1091840, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 1091840}, {'end': 1066389, 'name': 'HSCHR19LRC_LRC_S_CTG1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 1066389, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 1066389}, {'end': 1002682, 'name': 'HSCHR19LRC_LRC_T_CTG1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 1002682, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 1002682}, {'end': 987100, 'name': 'HSCHR19LRC_PGF1_CTG1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 987100, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 987100}, {'end': 796478, 'name': 'HSCHR19LRC_PGF2_CTG1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 796478, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 796478}, {'end': 200998, 'name': 'HG142_HG150_NOVEL_TEST', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 200998, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 200998}, {'end': 191409, 'name': 'HG151_NOVEL_TEST', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 191409, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 191409}, {'end': 278131, 'name': 'HSCHR17_4_CTG4', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 278131, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 278131}, {'end': 88070, 'name': 'HSCHR17_6_CTG4', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 88070, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 88070}, {'end': 70345, 'name': 'HSCHR17_5_CTG4', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 70345, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 70345}, {'end': 170222, 'name': 'HSCHR19_2_CTG3', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 170222, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 170222}, {'end': 152874, 'name': 'HSCHR12_3_CTG2_1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 152874, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 152874}, {'end': 173151, 'name': 'HSCHR3_1_CTG1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 173151, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 173151}, {'end': 96131, 'name': 'HSCHR2_2_CTG12', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 96131, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 96131}, {'end': 187824, 'name': 'HSCHR6_2_CTG5', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 187824, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 187824}, {'end': 162811, 'name': 'HSCHR22_1_CTG1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 162811, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 162811}, {'end': 74013, 'name': 'HSCHR22_2_CTG1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 74013, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 74013}, {'end': 270261, 'name': 'HSCHR17_1_CTG1', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 270261, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 270261}], 'chromosomes': [{'end': 180915260, 'name': '5', 'cytobands': [{'start': 46100001, 'stain': 'acen', 'end': 48400000, 'name': 'p11'}, {'start': 42500001, 'stain': 'gpos50', 'end': 46100000, 'name': 'p12'}, {'start': 38400001, 'stain': 'gneg', 'end': 42500000, 'name': 'p13.1'}, {'start': 33800001, 'stain': 'gpos25', 'end': 38400000, 'name': 'p13.2'}, {'start': 28900001, 'stain': 'gneg', 'end': 33800000, 'name': 'p13.3'}, {'start': 24600001, 'stain': 'gpos100', 'end': 28900000, 'name': 'p14.1'}, {'start': 23300001, 'stain': 'gneg', 'end': 24600000, 'name': 'p14.2'}, {'start': 18400001, 'stain': 'gpos100', 'end': 23300000, 'name': 'p14.3'}, {'start': 15000001, 'stain': 'gneg', 'end': 18400000, 'name': 'p15.1'}, {'start': 9800001, 'stain': 'gpos50', 'end': 15000000, 'name': 'p15.2'}, {'start': 6300001, 'stain': 'gneg', 'end': 9800000, 'name': 'p15.31'}, {'start': 4500001, 'stain': 'gpos25', 'end': 6300000, 'name': 'p15.32'}, {'start': 1, 'stain': 'gneg', 'end': 4500000, 'name': 'p15.33'}, {'start': 48400001, 'stain': 'acen', 'end': 50700000, 'name': 'q11.1'}, {'start': 50700001, 'stain': 'gneg', 'end': 58900000, 'name': 'q11.2'}, {'start': 58900001, 'stain': 'gpos75', 'end': 62900000, 'name': 'q12.1'}, {'start': 62900001, 'stain': 'gneg', 'end': 63200000, 'name': 'q12.2'}, {'start': 63200001, 'stain': 'gpos75', 'end': 66700000, 'name': 'q12.3'}, {'start': 66700001, 'stain': 'gneg', 'end': 68400000, 'name': 'q13.1'}, {'start': 68400001, 'stain': 'gpos50', 'end': 73300000, 'name': 'q13.2'}, {'start': 73300001, 'stain': 'gneg', 'end': 76900000, 'name': 'q13.3'}, {'start': 76900001, 'stain': 'gpos50', 'end': 81400000, 'name': 'q14.1'}, {'start': 81400001, 'stain': 'gneg', 'end': 82800000, 'name': 'q14.2'}, {'start': 82800001, 'stain': 'gpos100', 'end': 92300000, 'name': 'q14.3'}, {'start': 92300001, 'stain': 'gneg', 'end': 98200000, 'name': 'q15'}, {'start': 98200001, 'stain': 'gpos100', 'end': 102800000, 'name': 'q21.1'}, {'start': 102800001, 'stain': 'gneg', 'end': 104500000, 'name': 'q21.2'}, {'start': 104500001, 'stain': 'gpos100', 'end': 109600000, 'name': 'q21.3'}, {'start': 109600001, 'stain': 'gneg', 'end': 111500000, 'name': 'q22.1'}, {'start': 111500001, 'stain': 'gpos50', 'end': 113100000, 'name': 'q22.2'}, {'start': 113100001, 'stain': 'gneg', 'end': 115200000, 'name': 'q22.3'}, {'start': 115200001, 'stain': 'gpos100', 'end': 121400000, 'name': 'q23.1'}, {'start': 121400001, 'stain': 'gneg', 'end': 127300000, 'name': 'q23.2'}, {'start': 127300001, 'stain': 'gpos100', 'end': 130600000, 'name': 'q23.3'}, {'start': 130600001, 'stain': 'gneg', 'end': 136200000, 'name': 'q31.1'}, {'start': 136200001, 'stain': 'gpos25', 'end': 139500000, 'name': 'q31.2'}, {'start': 139500001, 'stain': 'gneg', 'end': 144500000, 'name': 'q31.3'}, {'start': 144500001, 'stain': 'gpos75', 'end': 149800000, 'name': 'q32'}, {'start': 149800001, 'stain': 'gneg', 'end': 152700000, 'name': 'q33.1'}, {'start': 152700001, 'stain': 'gpos50', 'end': 155700000, 'name': 'q33.2'}, {'start': 155700001, 'stain': 'gneg', 'end': 159900000, 'name': 'q33.3'}, {'start': 159900001, 'stain': 'gpos100', 'end': 168500000, 'name': 'q34'}, {'start': 168500001, 'stain': 'gneg', 'end': 172800000, 'name': 'q35.1'}, {'start': 172800001, 'stain': 'gpos25', 'end': 176600000, 'name': 'q35.2'}, {'start': 176600001, 'stain': 'gneg', 'end': 180915260, 'name': 'q35.3'}], 'start': 1, 'isCircular': 0, 'size': 180915260}, {'end': 59128983, 'name': '19', 'cytobands': [{'start': 24400001, 'stain': 'acen', 'end': 26500000, 'name': 'p11'}, {'start': 20000001, 'stain': 'gvar', 'end': 24400000, 'name': 'p12'}, {'start': 16300001, 'stain': 'gneg', 'end': 20000000, 'name': 'p13.11'}, {'start': 14000001, 'stain': 'gpos25', 'end': 16300000, 'name': 'p13.12'}, {'start': 13900001, 'stain': 'gneg', 'end': 14000000, 'name': 'p13.13'}, {'start': 6900001, 'stain': 'gpos25', 'end': 13900000, 'name': 'p13.2'}, {'start': 1, 'stain': 'gneg', 'end': 6900000, 'name': 'p13.3'}, {'start': 26500001, 'stain': 'acen', 'end': 28600000, 'name': 'q11'}, {'start': 28600001, 'stain': 'gvar', 'end': 32400000, 'name': 'q12'}, {'start': 32400001, 'stain': 'gneg', 'end': 35500000, 'name': 'q13.11'}, {'start': 35500001, 'stain': 'gpos25', 'end': 38300000, 'name': 'q13.12'}, {'start': 38300001, 'stain': 'gneg', 'end': 38700000, 'name': 'q13.13'}, {'start': 38700001, 'stain': 'gpos25', 'end': 43400000, 'name': 'q13.2'}, {'start': 43400001, 'stain': 'gneg', 'end': 45200000, 'name': 'q13.31'}, {'start': 45200001, 'stain': 'gpos25', 'end': 48000000, 'name': 'q13.32'}, {'start': 48000001, 'stain': 'gneg', 'end': 51400000, 'name': 'q13.33'}, {'start': 51400001, 'stain': 'gpos25', 'end': 53600000, 'name': 'q13.41'}, {'start': 53600001, 'stain': 'gneg', 'end': 56300000, 'name': 'q13.42'}, {'start': 56300001, 'stain': 'gpos25', 'end': 59128983, 'name': 'q13.43'}], 'start': 1, 'isCircular': 0, 'size': 59128983}, {'end': 135534747, 'name': '10', 'cytobands': [{'start': 38000001, 'stain': 'acen', 'end': 40200000, 'name': 'p11.1'}, {'start': 34400001, 'stain': 'gneg', 'end': 38000000, 'name': 'p11.21'}, {'start': 31300001, 'stain': 'gpos25', 'end': 34400000, 'name': 'p11.22'}, {'start': 29600001, 'stain': 'gneg', 'end': 31300000, 'name': 'p11.23'}, {'start': 24600001, 'stain': 'gpos50', 'end': 29600000, 'name': 'p12.1'}, {'start': 22600001, 'stain': 'gneg', 'end': 24600000, 'name': 'p12.2'}, {'start': 18700001, 'stain': 'gpos75', 'end': 22600000, 'name': 'p12.31'}, {'start': 18600001, 'stain': 'gneg', 'end': 18700000, 'name': 'p12.32'}, {'start': 17300001, 'stain': 'gpos75', 'end': 18600000, 'name': 'p12.33'}, {'start': 12200001, 'stain': 'gneg', 'end': 17300000, 'name': 'p13'}, {'start': 6600001, 'stain': 'gpos75', 'end': 12200000, 'name': 'p14'}, {'start': 3800001, 'stain': 'gneg', 'end': 6600000, 'name': 'p15.1'}, {'start': 3000001, 'stain': 'gpos25', 'end': 3800000, 'name': 'p15.2'}, {'start': 1, 'stain': 'gneg', 'end': 3000000, 'name': 'p15.3'}, {'start': 40200001, 'stain': 'acen', 'end': 42300000, 'name': 'q11.1'}, {'start': 42300001, 'stain': 'gneg', 'end': 46100000, 'name': 'q11.21'}, {'start': 46100001, 'stain': 'gpos25', 'end': 49900000, 'name': 'q11.22'}, {'start': 49900001, 'stain': 'gneg', 'end': 52900000, 'name': 'q11.23'}, {'start': 52900001, 'stain': 'gpos100', 'end': 61200000, 'name': 'q21.1'}, {'start': 61200001, 'stain': 'gneg', 'end': 64500000, 'name': 'q21.2'}, {'start': 64500001, 'stain': 'gpos100', 'end': 70600000, 'name': 'q21.3'}, {'start': 70600001, 'stain': 'gneg', 'end': 74900000, 'name': 'q22.1'}, {'start': 74900001, 'stain': 'gpos50', 'end': 77700000, 'name': 'q22.2'}, {'start': 77700001, 'stain': 'gneg', 'end': 82000000, 'name': 'q22.3'}, {'start': 82000001, 'stain': 'gpos100', 'end': 87900000, 'name': 'q23.1'}, {'start': 87900001, 'stain': 'gneg', 'end': 89500000, 'name': 'q23.2'}, {'start': 89500001, 'stain': 'gpos75', 'end': 92900000, 'name': 'q23.31'}, {'start': 92900001, 'stain': 'gneg', 'end': 94100000, 'name': 'q23.32'}, {'start': 94100001, 'stain': 'gpos50', 'end': 97000000, 'name': 'q23.33'}, {'start': 97000001, 'stain': 'gneg', 'end': 99300000, 'name': 'q24.1'}, {'start': 99300001, 'stain': 'gpos50', 'end': 101900000, 'name': 'q24.2'}, {'start': 101900001, 'stain': 'gneg', 'end': 103000000, 'name': 'q24.31'}, {'start': 103000001, 'stain': 'gpos25', 'end': 104900000, 'name': 'q24.32'}, {'start': 104900001, 'stain': 'gneg', 'end': 105800000, 'name': 'q24.33'}, {'start': 105800001, 'stain': 'gpos100', 'end': 111900000, 'name': 'q25.1'}, {'start': 111900001, 'stain': 'gneg', 'end': 114900000, 'name': 'q25.2'}, {'start': 114900001, 'stain': 'gpos75', 'end': 119100000, 'name': 'q25.3'}, {'start': 119100001, 'stain': 'gneg', 'end': 121700000, 'name': 'q26.11'}, {'start': 121700001, 'stain': 'gpos50', 'end': 123100000, 'name': 'q26.12'}, {'start': 123100001, 'stain': 'gneg', 'end': 127500000, 'name': 'q26.13'}, {'start': 127500001, 'stain': 'gpos50', 'end': 130600000, 'name': 'q26.2'}, {'start': 130600001, 'stain': 'gneg', 'end': 135534747, 'name': 'q26.3'}], 'start': 1, 'isCircular': 0, 'size': 135534747}, {'end': 191154276, 'name': '4', 'cytobands': [{'start': 48200001, 'stain': 'acen', 'end': 50400000, 'name': 'p11'}, {'start': 44600001, 'stain': 'gneg', 'end': 48200000, 'name': 'p12'}, {'start': 41200001, 'stain': 'gpos50', 'end': 44600000, 'name': 'p13'}, {'start': 35800001, 'stain': 'gneg', 'end': 41200000, 'name': 'p14'}, {'start': 27700001, 'stain': 'gpos100', 'end': 35800000, 'name': 'p15.1'}, {'start': 21300001, 'stain': 'gneg', 'end': 27700000, 'name': 'p15.2'}, {'start': 17800001, 'stain': 'gpos75', 'end': 21300000, 'name': 'p15.31'}, {'start': 15200001, 'stain': 'gneg', 'end': 17800000, 'name': 'p15.32'}, {'start': 11300001, 'stain': 'gpos50', 'end': 15200000, 'name': 'p15.33'}, {'start': 6000001, 'stain': 'gneg', 'end': 11300000, 'name': 'p16.1'}, {'start': 4500001, 'stain': 'gpos25', 'end': 6000000, 'name': 'p16.2'}, {'start': 1, 'stain': 'gneg', 'end': 4500000, 'name': 'p16.3'}, {'start': 50400001, 'stain': 'acen', 'end': 52700000, 'name': 'q11'}, {'start': 52700001, 'stain': 'gneg', 'end': 59500000, 'name': 'q12'}, {'start': 59500001, 'stain': 'gpos100', 'end': 66600000, 'name': 'q13.1'}, {'start': 66600001, 'stain': 'gneg', 'end': 70500000, 'name': 'q13.2'}, {'start': 70500001, 'stain': 'gpos75', 'end': 76300000, 'name': 'q13.3'}, {'start': 76300001, 'stain': 'gneg', 'end': 78900000, 'name': 'q21.1'}, {'start': 78900001, 'stain': 'gpos50', 'end': 82400000, 'name': 'q21.21'}, {'start': 82400001, 'stain': 'gneg', 'end': 84100000, 'name': 'q21.22'}, {'start': 84100001, 'stain': 'gpos25', 'end': 86900000, 'name': 'q21.23'}, {'start': 86900001, 'stain': 'gneg', 'end': 88000000, 'name': 'q21.3'}, {'start': 88000001, 'stain': 'gpos75', 'end': 93700000, 'name': 'q22.1'}, {'start': 93700001, 'stain': 'gneg', 'end': 95100000, 'name': 'q22.2'}, {'start': 95100001, 'stain': 'gpos75', 'end': 98800000, 'name': 'q22.3'}, {'start': 98800001, 'stain': 'gneg', 'end': 101100000, 'name': 'q23'}, {'start': 101100001, 'stain': 'gpos50', 'end': 107700000, 'name': 'q24'}, {'start': 107700001, 'stain': 'gneg', 'end': 114100000, 'name': 'q25'}, {'start': 114100001, 'stain': 'gpos75', 'end': 120800000, 'name': 'q26'}, {'start': 120800001, 'stain': 'gneg', 'end': 123800000, 'name': 'q27'}, {'start': 123800001, 'stain': 'gpos50', 'end': 128800000, 'name': 'q28.1'}, {'start': 128800001, 'stain': 'gneg', 'end': 131100000, 'name': 'q28.2'}, {'start': 131100001, 'stain': 'gpos100', 'end': 139500000, 'name': 'q28.3'}, {'start': 139500001, 'stain': 'gneg', 'end': 141500000, 'name': 'q31.1'}, {'start': 141500001, 'stain': 'gpos25', 'end': 146800000, 'name': 'q31.21'}, {'start': 146800001, 'stain': 'gneg', 'end': 148500000, 'name': 'q31.22'}, {'start': 148500001, 'stain': 'gpos25', 'end': 151100000, 'name': 'q31.23'}, {'start': 151100001, 'stain': 'gneg', 'end': 155600000, 'name': 'q31.3'}, {'start': 155600001, 'stain': 'gpos100', 'end': 161800000, 'name': 'q32.1'}, {'start': 161800001, 'stain': 'gneg', 'end': 164500000, 'name': 'q32.2'}, {'start': 164500001, 'stain': 'gpos100', 'end': 170100000, 'name': 'q32.3'}, {'start': 170100001, 'stain': 'gneg', 'end': 171900000, 'name': 'q33'}, {'start': 171900001, 'stain': 'gpos75', 'end': 176300000, 'name': 'q34.1'}, {'start': 176300001, 'stain': 'gneg', 'end': 177500000, 'name': 'q34.2'}, {'start': 177500001, 'stain': 'gpos100', 'end': 183200000, 'name': 'q34.3'}, {'start': 183200001, 'stain': 'gneg', 'end': 187100000, 'name': 'q35.1'}, {'start': 187100001, 'stain': 'gpos25', 'end': 191154276, 'name': 'q35.2'}], 'start': 1, 'isCircular': 0, 'size': 191154276}, {'end': 146364022, 'name': '8', 'cytobands': [{'start': 43100001, 'stain': 'acen', 'end': 45600000, 'name': 'p11.1'}, {'start': 39700001, 'stain': 'gneg', 'end': 43100000, 'name': 'p11.21'}, {'start': 38300001, 'stain': 'gpos25', 'end': 39700000, 'name': 'p11.22'}, {'start': 36500001, 'stain': 'gneg', 'end': 38300000, 'name': 'p11.23'}, {'start': 28800001, 'stain': 'gpos75', 'end': 36500000, 'name': 'p12'}, {'start': 27400001, 'stain': 'gneg', 'end': 28800000, 'name': 'p21.1'}, {'start': 23300001, 'stain': 'gpos50', 'end': 27400000, 'name': 'p21.2'}, {'start': 19000001, 'stain': 'gneg', 'end': 23300000, 'name': 'p21.3'}, {'start': 12700001, 'stain': 'gpos100', 'end': 19000000, 'name': 'p22'}, {'start': 6200001, 'stain': 'gneg', 'end': 12700000, 'name': 'p23.1'}, {'start': 2200001, 'stain': 'gpos75', 'end': 6200000, 'name': 'p23.2'}, {'start': 1, 'stain': 'gneg', 'end': 2200000, 'name': 'p23.3'}, {'start': 45600001, 'stain': 'acen', 'end': 48100000, 'name': 'q11.1'}, {'start': 48100001, 'stain': 'gneg', 'end': 52200000, 'name': 'q11.21'}, {'start': 52200001, 'stain': 'gpos75', 'end': 52600000, 'name': 'q11.22'}, {'start': 52600001, 'stain': 'gneg', 'end': 55500000, 'name': 'q11.23'}, {'start': 55500001, 'stain': 'gpos50', 'end': 61600000, 'name': 'q12.1'}, {'start': 61600001, 'stain': 'gneg', 'end': 62200000, 'name': 'q12.2'}, {'start': 62200001, 'stain': 'gpos50', 'end': 66000000, 'name': 'q12.3'}, {'start': 66000001, 'stain': 'gneg', 'end': 68000000, 'name': 'q13.1'}, {'start': 68000001, 'stain': 'gpos50', 'end': 70500000, 'name': 'q13.2'}, {'start': 70500001, 'stain': 'gneg', 'end': 73900000, 'name': 'q13.3'}, {'start': 73900001, 'stain': 'gpos100', 'end': 78300000, 'name': 'q21.11'}, {'start': 78300001, 'stain': 'gneg', 'end': 80100000, 'name': 'q21.12'}, {'start': 80100001, 'stain': 'gpos75', 'end': 84600000, 'name': 'q21.13'}, {'start': 84600001, 'stain': 'gneg', 'end': 86900000, 'name': 'q21.2'}, {'start': 86900001, 'stain': 'gpos100', 'end': 93300000, 'name': 'q21.3'}, {'start': 93300001, 'stain': 'gneg', 'end': 99000000, 'name': 'q22.1'}, {'start': 99000001, 'stain': 'gpos25', 'end': 101600000, 'name': 'q22.2'}, {'start': 101600001, 'stain': 'gneg', 'end': 106200000, 'name': 'q22.3'}, {'start': 106200001, 'stain': 'gpos75', 'end': 110500000, 'name': 'q23.1'}, {'start': 110500001, 'stain': 'gneg', 'end': 112100000, 'name': 'q23.2'}, {'start': 112100001, 'stain': 'gpos100', 'end': 117700000, 'name': 'q23.3'}, {'start': 117700001, 'stain': 'gneg', 'end': 119200000, 'name': 'q24.11'}, {'start': 119200001, 'stain': 'gpos50', 'end': 122500000, 'name': 'q24.12'}, {'start': 122500001, 'stain': 'gneg', 'end': 127300000, 'name': 'q24.13'}, {'start': 127300001, 'stain': 'gpos50', 'end': 131500000, 'name': 'q24.21'}, {'start': 131500001, 'stain': 'gneg', 'end': 136400000, 'name': 'q24.22'}, {'start': 136400001, 'stain': 'gpos75', 'end': 139900000, 'name': 'q24.23'}, {'start': 139900001, 'stain': 'gneg', 'end': 146364022, 'name': 'q24.3'}], 'start': 1, 'isCircular': 0, 'size': 146364022}, {'end': 63025520, 'name': '20', 'cytobands': [{'start': 25600001, 'stain': 'acen', 'end': 27500000, 'name': 'p11.1'}, {'start': 22300001, 'stain': 'gneg', 'end': 25600000, 'name': 'p11.21'}, {'start': 21300001, 'stain': 'gpos25', 'end': 22300000, 'name': 'p11.22'}, {'start': 17900001, 'stain': 'gneg', 'end': 21300000, 'name': 'p11.23'}, {'start': 12100001, 'stain': 'gpos75', 'end': 17900000, 'name': 'p12.1'}, {'start': 9200001, 'stain': 'gneg', 'end': 12100000, 'name': 'p12.2'}, {'start': 5100001, 'stain': 'gpos75', 'end': 9200000, 'name': 'p12.3'}, {'start': 1, 'stain': 'gneg', 'end': 5100000, 'name': 'p13'}, {'start': 27500001, 'stain': 'acen', 'end': 29400000, 'name': 'q11.1'}, {'start': 29400001, 'stain': 'gneg', 'end': 32100000, 'name': 'q11.21'}, {'start': 32100001, 'stain': 'gpos25', 'end': 34400000, 'name': 'q11.22'}, {'start': 34400001, 'stain': 'gneg', 'end': 37600000, 'name': 'q11.23'}, {'start': 37600001, 'stain': 'gpos75', 'end': 41700000, 'name': 'q12'}, {'start': 41700001, 'stain': 'gneg', 'end': 42100000, 'name': 'q13.11'}, {'start': 42100001, 'stain': 'gpos25', 'end': 46400000, 'name': 'q13.12'}, {'start': 46400001, 'stain': 'gneg', 'end': 49800000, 'name': 'q13.13'}, {'start': 49800001, 'stain': 'gpos75', 'end': 55000000, 'name': 'q13.2'}, {'start': 55000001, 'stain': 'gneg', 'end': 56500000, 'name': 'q13.31'}, {'start': 56500001, 'stain': 'gpos50', 'end': 58400000, 'name': 'q13.32'}, {'start': 58400001, 'stain': 'gneg', 'end': 63025520, 'name': 'q13.33'}], 'start': 1, 'isCircular': 0, 'size': 63025520}, {'end': 102531392, 'name': '15', 'cytobands': [{'start': 15800001, 'stain': 'acen', 'end': 19000000, 'name': 'p11.1'}, {'start': 8700001, 'stain': 'gvar', 'end': 15800000, 'name': 'p11.2'}, {'start': 3900001, 'stain': 'stalk', 'end': 8700000, 'name': 'p12'}, {'start': 1, 'stain': 'gvar', 'end': 3900000, 'name': 'p13'}, {'start': 19000001, 'stain': 'acen', 'end': 20700000, 'name': 'q11.1'}, {'start': 20700001, 'stain': 'gneg', 'end': 25700000, 'name': 'q11.2'}, {'start': 25700001, 'stain': 'gpos50', 'end': 28100000, 'name': 'q12'}, {'start': 28100001, 'stain': 'gneg', 'end': 30300000, 'name': 'q13.1'}, {'start': 30300001, 'stain': 'gpos50', 'end': 31200000, 'name': 'q13.2'}, {'start': 31200001, 'stain': 'gneg', 'end': 33600000, 'name': 'q13.3'}, {'start': 33600001, 'stain': 'gpos75', 'end': 40100000, 'name': 'q14'}, {'start': 40100001, 'stain': 'gneg', 'end': 42800000, 'name': 'q15.1'}, {'start': 42800001, 'stain': 'gpos25', 'end': 43600000, 'name': 'q15.2'}, {'start': 43600001, 'stain': 'gneg', 'end': 44800000, 'name': 'q15.3'}, {'start': 44800001, 'stain': 'gpos75', 'end': 49500000, 'name': 'q21.1'}, {'start': 49500001, 'stain': 'gneg', 'end': 52900000, 'name': 'q21.2'}, {'start': 52900001, 'stain': 'gpos75', 'end': 59100000, 'name': 'q21.3'}, {'start': 59100001, 'stain': 'gneg', 'end': 59300000, 'name': 'q22.1'}, {'start': 59300001, 'stain': 'gpos25', 'end': 63700000, 'name': 'q22.2'}, {'start': 63700001, 'stain': 'gneg', 'end': 67200000, 'name': 'q22.31'}, {'start': 67200001, 'stain': 'gpos25', 'end': 67300000, 'name': 'q22.32'}, {'start': 67300001, 'stain': 'gneg', 'end': 67500000, 'name': 'q22.33'}, {'start': 67500001, 'stain': 'gpos25', 'end': 72700000, 'name': 'q23'}, {'start': 72700001, 'stain': 'gneg', 'end': 75200000, 'name': 'q24.1'}, {'start': 75200001, 'stain': 'gpos25', 'end': 76600000, 'name': 'q24.2'}, {'start': 76600001, 'stain': 'gneg', 'end': 78300000, 'name': 'q24.3'}, {'start': 78300001, 'stain': 'gpos50', 'end': 81700000, 'name': 'q25.1'}, {'start': 81700001, 'stain': 'gneg', 'end': 85200000, 'name': 'q25.2'}, {'start': 85200001, 'stain': 'gpos50', 'end': 89100000, 'name': 'q25.3'}, {'start': 89100001, 'stain': 'gneg', 'end': 94300000, 'name': 'q26.1'}, {'start': 94300001, 'stain': 'gpos50', 'end': 98500000, 'name': 'q26.2'}, {'start': 98500001, 'stain': 'gneg', 'end': 102531392, 'name': 'q26.3'}], 'start': 1, 'isCircular': 0, 'size': 102531392}, {'end': 107349540, 'name': '14', 'cytobands': [{'start': 16100001, 'stain': 'acen', 'end': 17600000, 'name': 'p11.1'}, {'start': 8100001, 'stain': 'gvar', 'end': 16100000, 'name': 'p11.2'}, {'start': 3700001, 'stain': 'stalk', 'end': 8100000, 'name': 'p12'}, {'start': 1, 'stain': 'gvar', 'end': 3700000, 'name': 'p13'}, {'start': 17600001, 'stain': 'acen', 'end': 19100000, 'name': 'q11.1'}, {'start': 19100001, 'stain': 'gneg', 'end': 24600000, 'name': 'q11.2'}, {'start': 24600001, 'stain': 'gpos100', 'end': 33300000, 'name': 'q12'}, {'start': 33300001, 'stain': 'gneg', 'end': 35300000, 'name': 'q13.1'}, {'start': 35300001, 'stain': 'gpos50', 'end': 36600000, 'name': 'q13.2'}, {'start': 36600001, 'stain': 'gneg', 'end': 37800000, 'name': 'q13.3'}, {'start': 37800001, 'stain': 'gpos100', 'end': 43500000, 'name': 'q21.1'}, {'start': 43500001, 'stain': 'gneg', 'end': 47200000, 'name': 'q21.2'}, {'start': 47200001, 'stain': 'gpos100', 'end': 50900000, 'name': 'q21.3'}, {'start': 50900001, 'stain': 'gneg', 'end': 54100000, 'name': 'q22.1'}, {'start': 54100001, 'stain': 'gpos25', 'end': 55500000, 'name': 'q22.2'}, {'start': 55500001, 'stain': 'gneg', 'end': 58100000, 'name': 'q22.3'}, {'start': 58100001, 'stain': 'gpos75', 'end': 62100000, 'name': 'q23.1'}, {'start': 62100001, 'stain': 'gneg', 'end': 64800000, 'name': 'q23.2'}, {'start': 64800001, 'stain': 'gpos50', 'end': 67900000, 'name': 'q23.3'}, {'start': 67900001, 'stain': 'gneg', 'end': 70200000, 'name': 'q24.1'}, {'start': 70200001, 'stain': 'gpos50', 'end': 73800000, 'name': 'q24.2'}, {'start': 73800001, 'stain': 'gneg', 'end': 79300000, 'name': 'q24.3'}, {'start': 79300001, 'stain': 'gpos100', 'end': 83600000, 'name': 'q31.1'}, {'start': 83600001, 'stain': 'gneg', 'end': 84900000, 'name': 'q31.2'}, {'start': 84900001, 'stain': 'gpos100', 'end': 89800000, 'name': 'q31.3'}, {'start': 89800001, 'stain': 'gneg', 'end': 91900000, 'name': 'q32.11'}, {'start': 91900001, 'stain': 'gpos25', 'end': 94700000, 'name': 'q32.12'}, {'start': 94700001, 'stain': 'gneg', 'end': 96300000, 'name': 'q32.13'}, {'start': 96300001, 'stain': 'gpos50', 'end': 101400000, 'name': 'q32.2'}, {'start': 101400001, 'stain': 'gneg', 'end': 103200000, 'name': 'q32.31'}, {'start': 103200001, 'stain': 'gpos50', 'end': 104000000, 'name': 'q32.32'}, {'start': 104000001, 'stain': 'gneg', 'end': 107349540, 'name': 'q32.33'}], 'start': 1, 'isCircular': 0, 'size': 107349540}, {'end': 133851895, 'name': '12', 'cytobands': [{'start': 33300001, 'stain': 'acen', 'end': 35800000, 'name': 'p11.1'}, {'start': 30700001, 'stain': 'gneg', 'end': 33300000, 'name': 'p11.21'}, {'start': 27800001, 'stain': 'gpos50', 'end': 30700000, 'name': 'p11.22'}, {'start': 26500001, 'stain': 'gneg', 'end': 27800000, 'name': 'p11.23'}, {'start': 21300001, 'stain': 'gpos100', 'end': 26500000, 'name': 'p12.1'}, {'start': 20000001, 'stain': 'gneg', 'end': 21300000, 'name': 'p12.2'}, {'start': 14800001, 'stain': 'gpos100', 'end': 20000000, 'name': 'p12.3'}, {'start': 12800001, 'stain': 'gneg', 'end': 14800000, 'name': 'p13.1'}, {'start': 10100001, 'stain': 'gpos75', 'end': 12800000, 'name': 'p13.2'}, {'start': 5400001, 'stain': 'gneg', 'end': 10100000, 'name': 'p13.31'}, {'start': 3300001, 'stain': 'gpos25', 'end': 5400000, 'name': 'p13.32'}, {'start': 1, 'stain': 'gneg', 'end': 3300000, 'name': 'p13.33'}, {'start': 35800001, 'stain': 'acen', 'end': 38200000, 'name': 'q11'}, {'start': 38200001, 'stain': 'gpos100', 'end': 46400000, 'name': 'q12'}, {'start': 46400001, 'stain': 'gneg', 'end': 49100000, 'name': 'q13.11'}, {'start': 49100001, 'stain': 'gpos25', 'end': 51500000, 'name': 'q13.12'}, {'start': 51500001, 'stain': 'gneg', 'end': 54900000, 'name': 'q13.13'}, {'start': 54900001, 'stain': 'gpos25', 'end': 56600000, 'name': 'q13.2'}, {'start': 56600001, 'stain': 'gneg', 'end': 58100000, 'name': 'q13.3'}, {'start': 58100001, 'stain': 'gpos75', 'end': 63100000, 'name': 'q14.1'}, {'start': 63100001, 'stain': 'gneg', 'end': 65100000, 'name': 'q14.2'}, {'start': 65100001, 'stain': 'gpos50', 'end': 67700000, 'name': 'q14.3'}, {'start': 67700001, 'stain': 'gneg', 'end': 71500000, 'name': 'q15'}, {'start': 71500001, 'stain': 'gpos75', 'end': 75700000, 'name': 'q21.1'}, {'start': 75700001, 'stain': 'gneg', 'end': 80300000, 'name': 'q21.2'}, {'start': 80300001, 'stain': 'gpos100', 'end': 86700000, 'name': 'q21.31'}, {'start': 86700001, 'stain': 'gneg', 'end': 89000000, 'name': 'q21.32'}, {'start': 89000001, 'stain': 'gpos100', 'end': 92600000, 'name': 'q21.33'}, {'start': 92600001, 'stain': 'gneg', 'end': 96200000, 'name': 'q22'}, {'start': 96200001, 'stain': 'gpos75', 'end': 101600000, 'name': 'q23.1'}, {'start': 101600001, 'stain': 'gneg', 'end': 103800000, 'name': 'q23.2'}, {'start': 103800001, 'stain': 'gpos50', 'end': 109000000, 'name': 'q23.3'}, {'start': 109000001, 'stain': 'gneg', 'end': 111700000, 'name': 'q24.11'}, {'start': 111700001, 'stain': 'gpos25', 'end': 112300000, 'name': 'q24.12'}, {'start': 112300001, 'stain': 'gneg', 'end': 114300000, 'name': 'q24.13'}, {'start': 114300001, 'stain': 'gpos50', 'end': 116800000, 'name': 'q24.21'}, {'start': 116800001, 'stain': 'gneg', 'end': 118100000, 'name': 'q24.22'}, {'start': 118100001, 'stain': 'gpos50', 'end': 120700000, 'name': 'q24.23'}, {'start': 120700001, 'stain': 'gneg', 'end': 125900000, 'name': 'q24.31'}, {'start': 125900001, 'stain': 'gpos50', 'end': 129300000, 'name': 'q24.32'}, {'start': 129300001, 'stain': 'gneg', 'end': 133851895, 'name': 'q24.33'}], 'start': 1, 'isCircular': 0, 'size': 133851895}, {'end': 141213431, 'name': '9', 'cytobands': [{'start': 47300001, 'stain': 'acen', 'end': 49000000, 'name': 'p11.1'}, {'start': 43600001, 'stain': 'gneg', 'end': 47300000, 'name': 'p11.2'}, {'start': 41000001, 'stain': 'gpos50', 'end': 43600000, 'name': 'p12'}, {'start': 38400001, 'stain': 'gneg', 'end': 41000000, 'name': 'p13.1'}, {'start': 36300001, 'stain': 'gpos25', 'end': 38400000, 'name': 'p13.2'}, {'start': 33200001, 'stain': 'gneg', 'end': 36300000, 'name': 'p13.3'}, {'start': 28000001, 'stain': 'gpos100', 'end': 33200000, 'name': 'p21.1'}, {'start': 25600001, 'stain': 'gneg', 'end': 28000000, 'name': 'p21.2'}, {'start': 19900001, 'stain': 'gpos100', 'end': 25600000, 'name': 'p21.3'}, {'start': 18500001, 'stain': 'gneg', 'end': 19900000, 'name': 'p22.1'}, {'start': 16600001, 'stain': 'gpos25', 'end': 18500000, 'name': 'p22.2'}, {'start': 14200001, 'stain': 'gneg', 'end': 16600000, 'name': 'p22.3'}, {'start': 9000001, 'stain': 'gpos75', 'end': 14200000, 'name': 'p23'}, {'start': 4600001, 'stain': 'gneg', 'end': 9000000, 'name': 'p24.1'}, {'start': 2200001, 'stain': 'gpos25', 'end': 4600000, 'name': 'p24.2'}, {'start': 1, 'stain': 'gneg', 'end': 2200000, 'name': 'p24.3'}, {'start': 49000001, 'stain': 'acen', 'end': 50700000, 'name': 'q11'}, {'start': 50700001, 'stain': 'gvar', 'end': 65900000, 'name': 'q12'}, {'start': 65900001, 'stain': 'gneg', 'end': 68700000, 'name': 'q13'}, {'start': 68700001, 'stain': 'gpos25', 'end': 72200000, 'name': 'q21.11'}, {'start': 72200001, 'stain': 'gneg', 'end': 74000000, 'name': 'q21.12'}, {'start': 74000001, 'stain': 'gpos50', 'end': 79200000, 'name': 'q21.13'}, {'start': 79200001, 'stain': 'gneg', 'end': 81100000, 'name': 'q21.2'}, {'start': 81100001, 'stain': 'gpos50', 'end': 84100000, 'name': 'q21.31'}, {'start': 84100001, 'stain': 'gneg', 'end': 86900000, 'name': 'q21.32'}, {'start': 86900001, 'stain': 'gpos50', 'end': 90400000, 'name': 'q21.33'}, {'start': 90400001, 'stain': 'gneg', 'end': 91800000, 'name': 'q22.1'}, {'start': 91800001, 'stain': 'gpos25', 'end': 93900000, 'name': 'q22.2'}, {'start': 93900001, 'stain': 'gneg', 'end': 96600000, 'name': 'q22.31'}, {'start': 96600001, 'stain': 'gpos25', 'end': 99300000, 'name': 'q22.32'}, {'start': 99300001, 'stain': 'gneg', 'end': 102600000, 'name': 'q22.33'}, {'start': 102600001, 'stain': 'gpos100', 'end': 108200000, 'name': 'q31.1'}, {'start': 108200001, 'stain': 'gneg', 'end': 111300000, 'name': 'q31.2'}, {'start': 111300001, 'stain': 'gpos25', 'end': 114900000, 'name': 'q31.3'}, {'start': 114900001, 'stain': 'gneg', 'end': 117700000, 'name': 'q32'}, {'start': 117700001, 'stain': 'gpos75', 'end': 122500000, 'name': 'q33.1'}, {'start': 122500001, 'stain': 'gneg', 'end': 125800000, 'name': 'q33.2'}, {'start': 125800001, 'stain': 'gpos25', 'end': 130300000, 'name': 'q33.3'}, {'start': 130300001, 'stain': 'gneg', 'end': 133500000, 'name': 'q34.11'}, {'start': 133500001, 'stain': 'gpos25', 'end': 134000000, 'name': 'q34.12'}, {'start': 134000001, 'stain': 'gneg', 'end': 135900000, 'name': 'q34.13'}, {'start': 135900001, 'stain': 'gpos25', 'end': 137400000, 'name': 'q34.2'}, {'start': 137400001, 'stain': 'gneg', 'end': 141213431, 'name': 'q34.3'}], 'start': 1, 'isCircular': 0, 'size': 141213431}, {'end': 198022430, 'name': '3', 'cytobands': [{'start': 87900001, 'stain': 'acen', 'end': 91000000, 'name': 'p11.1'}, {'start': 87200001, 'stain': 'gneg', 'end': 87900000, 'name': 'p11.2'}, {'start': 83500001, 'stain': 'gpos75', 'end': 87200000, 'name': 'p12.1'}, {'start': 79800001, 'stain': 'gneg', 'end': 83500000, 'name': 'p12.2'}, {'start': 74200001, 'stain': 'gpos75', 'end': 79800000, 'name': 'p12.3'}, {'start': 69800001, 'stain': 'gneg', 'end': 74200000, 'name': 'p13'}, {'start': 63700001, 'stain': 'gpos50', 'end': 69800000, 'name': 'p14.1'}, {'start': 58600001, 'stain': 'gneg', 'end': 63700000, 'name': 'p14.2'}, {'start': 54400001, 'stain': 'gpos50', 'end': 58600000, 'name': 'p14.3'}, {'start': 52300001, 'stain': 'gneg', 'end': 54400000, 'name': 'p21.1'}, {'start': 50600001, 'stain': 'gpos25', 'end': 52300000, 'name': 'p21.2'}, {'start': 44200001, 'stain': 'gneg', 'end': 50600000, 'name': 'p21.31'}, {'start': 44100001, 'stain': 'gpos50', 'end': 44200000, 'name': 'p21.32'}, {'start': 43700001, 'stain': 'gneg', 'end': 44100000, 'name': 'p21.33'}, {'start': 39400001, 'stain': 'gpos75', 'end': 43700000, 'name': 'p22.1'}, {'start': 36500001, 'stain': 'gneg', 'end': 39400000, 'name': 'p22.2'}, {'start': 32100001, 'stain': 'gpos50', 'end': 36500000, 'name': 'p22.3'}, {'start': 30900001, 'stain': 'gneg', 'end': 32100000, 'name': 'p23'}, {'start': 26400001, 'stain': 'gpos75', 'end': 30900000, 'name': 'p24.1'}, {'start': 23900001, 'stain': 'gneg', 'end': 26400000, 'name': 'p24.2'}, {'start': 16400001, 'stain': 'gpos100', 'end': 23900000, 'name': 'p24.3'}, {'start': 13300001, 'stain': 'gneg', 'end': 16400000, 'name': 'p25.1'}, {'start': 11800001, 'stain': 'gpos25', 'end': 13300000, 'name': 'p25.2'}, {'start': 8700001, 'stain': 'gneg', 'end': 11800000, 'name': 'p25.3'}, {'start': 4000001, 'stain': 'gpos50', 'end': 8700000, 'name': 'p26.1'}, {'start': 2800001, 'stain': 'gneg', 'end': 4000000, 'name': 'p26.2'}, {'start': 1, 'stain': 'gpos50', 'end': 2800000, 'name': 'p26.3'}, {'start': 91000001, 'stain': 'acen', 'end': 93900000, 'name': 'q11.1'}, {'start': 93900001, 'stain': 'gvar', 'end': 98300000, 'name': 'q11.2'}, {'start': 98300001, 'stain': 'gneg', 'end': 100000000, 'name': 'q12.1'}, {'start': 100000001, 'stain': 'gpos25', 'end': 100900000, 'name': 'q12.2'}, {'start': 100900001, 'stain': 'gneg', 'end': 102800000, 'name': 'q12.3'}, {'start': 102800001, 'stain': 'gpos75', 'end': 106200000, 'name': 'q13.11'}, {'start': 106200001, 'stain': 'gneg', 'end': 107900000, 'name': 'q13.12'}, {'start': 107900001, 'stain': 'gpos50', 'end': 111300000, 'name': 'q13.13'}, {'start': 111300001, 'stain': 'gneg', 'end': 113500000, 'name': 'q13.2'}, {'start': 113500001, 'stain': 'gpos75', 'end': 117300000, 'name': 'q13.31'}, {'start': 117300001, 'stain': 'gneg', 'end': 119000000, 'name': 'q13.32'}, {'start': 119000001, 'stain': 'gpos75', 'end': 121900000, 'name': 'q13.33'}, {'start': 121900001, 'stain': 'gneg', 'end': 123800000, 'name': 'q21.1'}, {'start': 123800001, 'stain': 'gpos25', 'end': 125800000, 'name': 'q21.2'}, {'start': 125800001, 'stain': 'gneg', 'end': 129200000, 'name': 'q21.3'}, {'start': 129200001, 'stain': 'gpos25', 'end': 133700000, 'name': 'q22.1'}, {'start': 133700001, 'stain': 'gneg', 'end': 135700000, 'name': 'q22.2'}, {'start': 135700001, 'stain': 'gpos25', 'end': 138700000, 'name': 'q22.3'}, {'start': 138700001, 'stain': 'gneg', 'end': 142800000, 'name': 'q23'}, {'start': 142800001, 'stain': 'gpos100', 'end': 148900000, 'name': 'q24'}, {'start': 148900001, 'stain': 'gneg', 'end': 152100000, 'name': 'q25.1'}, {'start': 152100001, 'stain': 'gpos50', 'end': 155000000, 'name': 'q25.2'}, {'start': 155000001, 'stain': 'gneg', 'end': 157000000, 'name': 'q25.31'}, {'start': 157000001, 'stain': 'gpos50', 'end': 159000000, 'name': 'q25.32'}, {'start': 159000001, 'stain': 'gneg', 'end': 160700000, 'name': 'q25.33'}, {'start': 160700001, 'stain': 'gpos100', 'end': 167600000, 'name': 'q26.1'}, {'start': 167600001, 'stain': 'gneg', 'end': 170900000, 'name': 'q26.2'}, {'start': 170900001, 'stain': 'gpos75', 'end': 175700000, 'name': 'q26.31'}, {'start': 175700001, 'stain': 'gneg', 'end': 179000000, 'name': 'q26.32'}, {'start': 179000001, 'stain': 'gpos75', 'end': 182700000, 'name': 'q26.33'}, {'start': 182700001, 'stain': 'gneg', 'end': 184500000, 'name': 'q27.1'}, {'start': 184500001, 'stain': 'gpos25', 'end': 186000000, 'name': 'q27.2'}, {'start': 186000001, 'stain': 'gneg', 'end': 187900000, 'name': 'q27.3'}, {'start': 187900001, 'stain': 'gpos75', 'end': 192300000, 'name': 'q28'}, {'start': 192300001, 'stain': 'gneg', 'end': 198022430, 'name': 'q29'}], 'start': 1, 'isCircular': 0, 'size': 198022430}, {'end': 155270560, 'name': 'X', 'cytobands': [{'start': 58100001, 'stain': 'acen', 'end': 60600000, 'name': 'p11.1'}, {'start': 54800001, 'stain': 'gneg', 'end': 58100000, 'name': 'p11.21'}, {'start': 49800001, 'stain': 'gpos25', 'end': 54800000, 'name': 'p11.22'}, {'start': 46400001, 'stain': 'gneg', 'end': 49800000, 'name': 'p11.23'}, {'start': 42400001, 'stain': 'gpos75', 'end': 46400000, 'name': 'p11.3'}, {'start': 37600001, 'stain': 'gneg', 'end': 42400000, 'name': 'p11.4'}, {'start': 31500001, 'stain': 'gpos100', 'end': 37600000, 'name': 'p21.1'}, {'start': 29300001, 'stain': 'gneg', 'end': 31500000, 'name': 'p21.2'}, {'start': 24900001, 'stain': 'gpos100', 'end': 29300000, 'name': 'p21.3'}, {'start': 21900001, 'stain': 'gneg', 'end': 24900000, 'name': 'p22.11'}, {'start': 19300001, 'stain': 'gpos50', 'end': 21900000, 'name': 'p22.12'}, {'start': 17100001, 'stain': 'gneg', 'end': 19300000, 'name': 'p22.13'}, {'start': 9500001, 'stain': 'gpos50', 'end': 17100000, 'name': 'p22.2'}, {'start': 6000001, 'stain': 'gneg', 'end': 9500000, 'name': 'p22.31'}, {'start': 4300001, 'stain': 'gpos50', 'end': 6000000, 'name': 'p22.32'}, {'start': 1, 'stain': 'gneg', 'end': 4300000, 'name': 'p22.33'}, {'start': 60600001, 'stain': 'acen', 'end': 63000000, 'name': 'q11.1'}, {'start': 63000001, 'stain': 'gneg', 'end': 64600000, 'name': 'q11.2'}, {'start': 64600001, 'stain': 'gpos50', 'end': 67800000, 'name': 'q12'}, {'start': 67800001, 'stain': 'gneg', 'end': 71800000, 'name': 'q13.1'}, {'start': 71800001, 'stain': 'gpos50', 'end': 73900000, 'name': 'q13.2'}, {'start': 73900001, 'stain': 'gneg', 'end': 76000000, 'name': 'q13.3'}, {'start': 76000001, 'stain': 'gpos100', 'end': 84600000, 'name': 'q21.1'}, {'start': 84600001, 'stain': 'gneg', 'end': 86200000, 'name': 'q21.2'}, {'start': 86200001, 'stain': 'gpos100', 'end': 91800000, 'name': 'q21.31'}, {'start': 91800001, 'stain': 'gneg', 'end': 93500000, 'name': 'q21.32'}, {'start': 93500001, 'stain': 'gpos75', 'end': 98300000, 'name': 'q21.33'}, {'start': 98300001, 'stain': 'gneg', 'end': 102600000, 'name': 'q22.1'}, {'start': 102600001, 'stain': 'gpos50', 'end': 103700000, 'name': 'q22.2'}, {'start': 103700001, 'stain': 'gneg', 'end': 108700000, 'name': 'q22.3'}, {'start': 108700001, 'stain': 'gpos75', 'end': 116500000, 'name': 'q23'}, {'start': 116500001, 'stain': 'gneg', 'end': 120900000, 'name': 'q24'}, {'start': 120900001, 'stain': 'gpos100', 'end': 128700000, 'name': 'q25'}, {'start': 128700001, 'stain': 'gneg', 'end': 130400000, 'name': 'q26.1'}, {'start': 130400001, 'stain': 'gpos25', 'end': 133600000, 'name': 'q26.2'}, {'start': 133600001, 'stain': 'gneg', 'end': 138000000, 'name': 'q26.3'}, {'start': 138000001, 'stain': 'gpos75', 'end': 140300000, 'name': 'q27.1'}, {'start': 140300001, 'stain': 'gneg', 'end': 142100000, 'name': 'q27.2'}, {'start': 142100001, 'stain': 'gpos100', 'end': 147100000, 'name': 'q27.3'}, {'start': 147100001, 'stain': 'gneg', 'end': 155270560, 'name': 'q28'}], 'start': 1, 'isCircular': 0, 'size': 155270560}, {'end': 171115067, 'name': '6', 'cytobands': [{'start': 58700001, 'stain': 'acen', 'end': 61000000, 'name': 'p11.1'}, {'start': 57000001, 'stain': 'gneg', 'end': 58700000, 'name': 'p11.2'}, {'start': 52900001, 'stain': 'gpos100', 'end': 57000000, 'name': 'p12.1'}, {'start': 51800001, 'stain': 'gneg', 'end': 52900000, 'name': 'p12.2'}, {'start': 46200001, 'stain': 'gpos100', 'end': 51800000, 'name': 'p12.3'}, {'start': 40500001, 'stain': 'gneg', 'end': 46200000, 'name': 'p21.1'}, {'start': 36600001, 'stain': 'gpos25', 'end': 40500000, 'name': 'p21.2'}, {'start': 33500001, 'stain': 'gneg', 'end': 36600000, 'name': 'p21.31'}, {'start': 32100001, 'stain': 'gpos25', 'end': 33500000, 'name': 'p21.32'}, {'start': 30400001, 'stain': 'gneg', 'end': 32100000, 'name': 'p21.33'}, {'start': 27000001, 'stain': 'gpos50', 'end': 30400000, 'name': 'p22.1'}, {'start': 25200001, 'stain': 'gneg', 'end': 27000000, 'name': 'p22.2'}, {'start': 15200001, 'stain': 'gpos75', 'end': 25200000, 'name': 'p22.3'}, {'start': 13400001, 'stain': 'gneg', 'end': 15200000, 'name': 'p23'}, {'start': 11600001, 'stain': 'gpos25', 'end': 13400000, 'name': 'p24.1'}, {'start': 10600001, 'stain': 'gneg', 'end': 11600000, 'name': 'p24.2'}, {'start': 7100001, 'stain': 'gpos50', 'end': 10600000, 'name': 'p24.3'}, {'start': 4200001, 'stain': 'gneg', 'end': 7100000, 'name': 'p25.1'}, {'start': 2300001, 'stain': 'gpos25', 'end': 4200000, 'name': 'p25.2'}, {'start': 1, 'stain': 'gneg', 'end': 2300000, 'name': 'p25.3'}, {'start': 61000001, 'stain': 'acen', 'end': 63300000, 'name': 'q11.1'}, {'start': 63300001, 'stain': 'gneg', 'end': 63400000, 'name': 'q11.2'}, {'start': 63400001, 'stain': 'gpos100', 'end': 70000000, 'name': 'q12'}, {'start': 70000001, 'stain': 'gneg', 'end': 75900000, 'name': 'q13'}, {'start': 75900001, 'stain': 'gpos50', 'end': 83900000, 'name': 'q14.1'}, {'start': 83900001, 'stain': 'gneg', 'end': 84900000, 'name': 'q14.2'}, {'start': 84900001, 'stain': 'gpos50', 'end': 88000000, 'name': 'q14.3'}, {'start': 88000001, 'stain': 'gneg', 'end': 93100000, 'name': 'q15'}, {'start': 93100001, 'stain': 'gpos100', 'end': 99500000, 'name': 'q16.1'}, {'start': 99500001, 'stain': 'gneg', 'end': 100600000, 'name': 'q16.2'}, {'start': 100600001, 'stain': 'gpos100', 'end': 105500000, 'name': 'q16.3'}, {'start': 105500001, 'stain': 'gneg', 'end': 114600000, 'name': 'q21'}, {'start': 114600001, 'stain': 'gpos75', 'end': 118300000, 'name': 'q22.1'}, {'start': 118300001, 'stain': 'gneg', 'end': 118500000, 'name': 'q22.2'}, {'start': 118500001, 'stain': 'gpos100', 'end': 126100000, 'name': 'q22.31'}, {'start': 126100001, 'stain': 'gneg', 'end': 127100000, 'name': 'q22.32'}, {'start': 127100001, 'stain': 'gpos75', 'end': 130300000, 'name': 'q22.33'}, {'start': 130300001, 'stain': 'gneg', 'end': 131200000, 'name': 'q23.1'}, {'start': 131200001, 'stain': 'gpos50', 'end': 135200000, 'name': 'q23.2'}, {'start': 135200001, 'stain': 'gneg', 'end': 139000000, 'name': 'q23.3'}, {'start': 139000001, 'stain': 'gpos75', 'end': 142800000, 'name': 'q24.1'}, {'start': 142800001, 'stain': 'gneg', 'end': 145600000, 'name': 'q24.2'}, {'start': 145600001, 'stain': 'gpos75', 'end': 149000000, 'name': 'q24.3'}, {'start': 149000001, 'stain': 'gneg', 'end': 152500000, 'name': 'q25.1'}, {'start': 152500001, 'stain': 'gpos50', 'end': 155500000, 'name': 'q25.2'}, {'start': 155500001, 'stain': 'gneg', 'end': 161000000, 'name': 'q25.3'}, {'start': 161000001, 'stain': 'gpos50', 'end': 164500000, 'name': 'q26'}, {'start': 164500001, 'stain': 'gneg', 'end': 171115067, 'name': 'q27'}], 'start': 1, 'isCircular': 0, 'size': 171115067}, {'end': 90354753, 'name': '16', 'cytobands': [{'start': 34600001, 'stain': 'acen', 'end': 36600000, 'name': 'p11.1'}, {'start': 28100001, 'stain': 'gneg', 'end': 34600000, 'name': 'p11.2'}, {'start': 24200001, 'stain': 'gpos50', 'end': 28100000, 'name': 'p12.1'}, {'start': 21200001, 'stain': 'gneg', 'end': 24200000, 'name': 'p12.2'}, {'start': 16800001, 'stain': 'gpos50', 'end': 21200000, 'name': 'p12.3'}, {'start': 14800001, 'stain': 'gneg', 'end': 16800000, 'name': 'p13.11'}, {'start': 12600001, 'stain': 'gpos50', 'end': 14800000, 'name': 'p13.12'}, {'start': 10500001, 'stain': 'gneg', 'end': 12600000, 'name': 'p13.13'}, {'start': 7900001, 'stain': 'gpos50', 'end': 10500000, 'name': 'p13.2'}, {'start': 1, 'stain': 'gneg', 'end': 7900000, 'name': 'p13.3'}, {'start': 36600001, 'stain': 'acen', 'end': 38600000, 'name': 'q11.1'}, {'start': 38600001, 'stain': 'gvar', 'end': 47000000, 'name': 'q11.2'}, {'start': 47000001, 'stain': 'gneg', 'end': 52600000, 'name': 'q12.1'}, {'start': 52600001, 'stain': 'gpos50', 'end': 56700000, 'name': 'q12.2'}, {'start': 56700001, 'stain': 'gneg', 'end': 57400000, 'name': 'q13'}, {'start': 57400001, 'stain': 'gpos100', 'end': 66700000, 'name': 'q21'}, {'start': 66700001, 'stain': 'gneg', 'end': 70800000, 'name': 'q22.1'}, {'start': 70800001, 'stain': 'gpos50', 'end': 72900000, 'name': 'q22.2'}, {'start': 72900001, 'stain': 'gneg', 'end': 74100000, 'name': 'q22.3'}, {'start': 74100001, 'stain': 'gpos75', 'end': 79200000, 'name': 'q23.1'}, {'start': 79200001, 'stain': 'gneg', 'end': 81700000, 'name': 'q23.2'}, {'start': 81700001, 'stain': 'gpos50', 'end': 84200000, 'name': 'q23.3'}, {'start': 84200001, 'stain': 'gneg', 'end': 87100000, 'name': 'q24.1'}, {'start': 87100001, 'stain': 'gpos25', 'end': 88700000, 'name': 'q24.2'}, {'start': 88700001, 'stain': 'gneg', 'end': 90354753, 'name': 'q24.3'}], 'start': 1, 'isCircular': 0, 'size': 90354753}, {'end': 115169878, 'name': '13', 'cytobands': [{'start': 16300001, 'stain': 'acen', 'end': 17900000, 'name': 'p11.1'}, {'start': 10000001, 'stain': 'gvar', 'end': 16300000, 'name': 'p11.2'}, {'start': 4500001, 'stain': 'stalk', 'end': 10000000, 'name': 'p12'}, {'start': 1, 'stain': 'gvar', 'end': 4500000, 'name': 'p13'}, {'start': 17900001, 'stain': 'acen', 'end': 19500000, 'name': 'q11'}, {'start': 19500001, 'stain': 'gneg', 'end': 23300000, 'name': 'q12.11'}, {'start': 23300001, 'stain': 'gpos25', 'end': 25500000, 'name': 'q12.12'}, {'start': 25500001, 'stain': 'gneg', 'end': 27800000, 'name': 'q12.13'}, {'start': 27800001, 'stain': 'gpos25', 'end': 28900000, 'name': 'q12.2'}, {'start': 28900001, 'stain': 'gneg', 'end': 32200000, 'name': 'q12.3'}, {'start': 32200001, 'stain': 'gpos50', 'end': 34000000, 'name': 'q13.1'}, {'start': 34000001, 'stain': 'gneg', 'end': 35500000, 'name': 'q13.2'}, {'start': 35500001, 'stain': 'gpos75', 'end': 40100000, 'name': 'q13.3'}, {'start': 40100001, 'stain': 'gneg', 'end': 45200000, 'name': 'q14.11'}, {'start': 45200001, 'stain': 'gpos25', 'end': 45800000, 'name': 'q14.12'}, {'start': 45800001, 'stain': 'gneg', 'end': 47300000, 'name': 'q14.13'}, {'start': 47300001, 'stain': 'gpos50', 'end': 50900000, 'name': 'q14.2'}, {'start': 50900001, 'stain': 'gneg', 'end': 55300000, 'name': 'q14.3'}, {'start': 55300001, 'stain': 'gpos100', 'end': 59600000, 'name': 'q21.1'}, {'start': 59600001, 'stain': 'gneg', 'end': 62300000, 'name': 'q21.2'}, {'start': 62300001, 'stain': 'gpos75', 'end': 65700000, 'name': 'q21.31'}, {'start': 65700001, 'stain': 'gneg', 'end': 68600000, 'name': 'q21.32'}, {'start': 68600001, 'stain': 'gpos100', 'end': 73300000, 'name': 'q21.33'}, {'start': 73300001, 'stain': 'gneg', 'end': 75400000, 'name': 'q22.1'}, {'start': 75400001, 'stain': 'gpos50', 'end': 77200000, 'name': 'q22.2'}, {'start': 77200001, 'stain': 'gneg', 'end': 79000000, 'name': 'q22.3'}, {'start': 79000001, 'stain': 'gpos100', 'end': 87700000, 'name': 'q31.1'}, {'start': 87700001, 'stain': 'gneg', 'end': 90000000, 'name': 'q31.2'}, {'start': 90000001, 'stain': 'gpos100', 'end': 95000000, 'name': 'q31.3'}, {'start': 95000001, 'stain': 'gneg', 'end': 98200000, 'name': 'q32.1'}, {'start': 98200001, 'stain': 'gpos25', 'end': 99300000, 'name': 'q32.2'}, {'start': 99300001, 'stain': 'gneg', 'end': 101700000, 'name': 'q32.3'}, {'start': 101700001, 'stain': 'gpos100', 'end': 104800000, 'name': 'q33.1'}, {'start': 104800001, 'stain': 'gneg', 'end': 107000000, 'name': 'q33.2'}, {'start': 107000001, 'stain': 'gpos100', 'end': 110300000, 'name': 'q33.3'}, {'start': 110300001, 'stain': 'gneg', 'end': 115169878, 'name': 'q34'}], 'start': 1, 'isCircular': 0, 'size': 115169878}, {'end': 78077248, 'name': '18', 'cytobands': [{'start': 15400001, 'stain': 'acen', 'end': 17200000, 'name': 'p11.1'}, {'start': 10900001, 'stain': 'gneg', 'end': 15400000, 'name': 'p11.21'}, {'start': 8500001, 'stain': 'gpos25', 'end': 10900000, 'name': 'p11.22'}, {'start': 7100001, 'stain': 'gneg', 'end': 8500000, 'name': 'p11.23'}, {'start': 2900001, 'stain': 'gpos50', 'end': 7100000, 'name': 'p11.31'}, {'start': 1, 'stain': 'gneg', 'end': 2900000, 'name': 'p11.32'}, {'start': 17200001, 'stain': 'acen', 'end': 19000000, 'name': 'q11.1'}, {'start': 19000001, 'stain': 'gneg', 'end': 25000000, 'name': 'q11.2'}, {'start': 25000001, 'stain': 'gpos100', 'end': 32700000, 'name': 'q12.1'}, {'start': 32700001, 'stain': 'gneg', 'end': 37200000, 'name': 'q12.2'}, {'start': 37200001, 'stain': 'gpos75', 'end': 43500000, 'name': 'q12.3'}, {'start': 43500001, 'stain': 'gneg', 'end': 48200000, 'name': 'q21.1'}, {'start': 48200001, 'stain': 'gpos75', 'end': 53800000, 'name': 'q21.2'}, {'start': 53800001, 'stain': 'gneg', 'end': 56200000, 'name': 'q21.31'}, {'start': 56200001, 'stain': 'gpos50', 'end': 59000000, 'name': 'q21.32'}, {'start': 59000001, 'stain': 'gneg', 'end': 61600000, 'name': 'q21.33'}, {'start': 61600001, 'stain': 'gpos100', 'end': 66800000, 'name': 'q22.1'}, {'start': 66800001, 'stain': 'gneg', 'end': 68700000, 'name': 'q22.2'}, {'start': 68700001, 'stain': 'gpos25', 'end': 73100000, 'name': 'q22.3'}, {'start': 73100001, 'stain': 'gneg', 'end': 78077248, 'name': 'q23'}], 'start': 1, 'isCircular': 0, 'size': 78077248}, {'end': 249250621, 'name': '1', 'cytobands': [{'start': 121500001, 'stain': 'acen', 'end': 125000000, 'name': 'p11.1'}, {'start': 120600001, 'stain': 'gneg', 'end': 121500000, 'name': 'p11.2'}, {'start': 117800001, 'stain': 'gpos50', 'end': 120600000, 'name': 'p12'}, {'start': 116100001, 'stain': 'gneg', 'end': 117800000, 'name': 'p13.1'}, {'start': 111800001, 'stain': 'gpos50', 'end': 116100000, 'name': 'p13.2'}, {'start': 107200001, 'stain': 'gneg', 'end': 111800000, 'name': 'p13.3'}, {'start': 102200001, 'stain': 'gpos100', 'end': 107200000, 'name': 'p21.1'}, {'start': 99700001, 'stain': 'gneg', 'end': 102200000, 'name': 'p21.2'}, {'start': 94700001, 'stain': 'gpos75', 'end': 99700000, 'name': 'p21.3'}, {'start': 92000001, 'stain': 'gneg', 'end': 94700000, 'name': 'p22.1'}, {'start': 88400001, 'stain': 'gpos75', 'end': 92000000, 'name': 'p22.2'}, {'start': 84900001, 'stain': 'gneg', 'end': 88400000, 'name': 'p22.3'}, {'start': 69700001, 'stain': 'gpos100', 'end': 84900000, 'name': 'p31.1'}, {'start': 68900001, 'stain': 'gneg', 'end': 69700000, 'name': 'p31.2'}, {'start': 61300001, 'stain': 'gpos50', 'end': 68900000, 'name': 'p31.3'}, {'start': 59000001, 'stain': 'gneg', 'end': 61300000, 'name': 'p32.1'}, {'start': 56100001, 'stain': 'gpos50', 'end': 59000000, 'name': 'p32.2'}, {'start': 50700001, 'stain': 'gneg', 'end': 56100000, 'name': 'p32.3'}, {'start': 46800001, 'stain': 'gpos75', 'end': 50700000, 'name': 'p33'}, {'start': 44100001, 'stain': 'gneg', 'end': 46800000, 'name': 'p34.1'}, {'start': 40100001, 'stain': 'gpos25', 'end': 44100000, 'name': 'p34.2'}, {'start': 34600001, 'stain': 'gneg', 'end': 40100000, 'name': 'p34.3'}, {'start': 32400001, 'stain': 'gpos25', 'end': 34600000, 'name': 'p35.1'}, {'start': 30200001, 'stain': 'gneg', 'end': 32400000, 'name': 'p35.2'}, {'start': 28000001, 'stain': 'gpos25', 'end': 30200000, 'name': 'p35.3'}, {'start': 23900001, 'stain': 'gneg', 'end': 28000000, 'name': 'p36.11'}, {'start': 20400001, 'stain': 'gpos25', 'end': 23900000, 'name': 'p36.12'}, {'start': 16200001, 'stain': 'gneg', 'end': 20400000, 'name': 'p36.13'}, {'start': 12700001, 'stain': 'gpos50', 'end': 16200000, 'name': 'p36.21'}, {'start': 9200001, 'stain': 'gneg', 'end': 12700000, 'name': 'p36.22'}, {'start': 7200001, 'stain': 'gpos25', 'end': 9200000, 'name': 'p36.23'}, {'start': 5400001, 'stain': 'gneg', 'end': 7200000, 'name': 'p36.31'}, {'start': 2300001, 'stain': 'gpos25', 'end': 5400000, 'name': 'p36.32'}, {'start': 1, 'stain': 'gneg', 'end': 2300000, 'name': 'p36.33'}, {'start': 125000001, 'stain': 'acen', 'end': 128900000, 'name': 'q11'}, {'start': 128900001, 'stain': 'gvar', 'end': 142600000, 'name': 'q12'}, {'start': 142600001, 'stain': 'gneg', 'end': 147000000, 'name': 'q21.1'}, {'start': 147000001, 'stain': 'gpos50', 'end': 150300000, 'name': 'q21.2'}, {'start': 150300001, 'stain': 'gneg', 'end': 155000000, 'name': 'q21.3'}, {'start': 155000001, 'stain': 'gpos50', 'end': 156500000, 'name': 'q22'}, {'start': 156500001, 'stain': 'gneg', 'end': 159100000, 'name': 'q23.1'}, {'start': 159100001, 'stain': 'gpos50', 'end': 160500000, 'name': 'q23.2'}, {'start': 160500001, 'stain': 'gneg', 'end': 165500000, 'name': 'q23.3'}, {'start': 165500001, 'stain': 'gpos50', 'end': 167200000, 'name': 'q24.1'}, {'start': 167200001, 'stain': 'gneg', 'end': 170900000, 'name': 'q24.2'}, {'start': 170900001, 'stain': 'gpos75', 'end': 172900000, 'name': 'q24.3'}, {'start': 172900001, 'stain': 'gneg', 'end': 176000000, 'name': 'q25.1'}, {'start': 176000001, 'stain': 'gpos50', 'end': 180300000, 'name': 'q25.2'}, {'start': 180300001, 'stain': 'gneg', 'end': 185800000, 'name': 'q25.3'}, {'start': 185800001, 'stain': 'gpos100', 'end': 190800000, 'name': 'q31.1'}, {'start': 190800001, 'stain': 'gneg', 'end': 193800000, 'name': 'q31.2'}, {'start': 193800001, 'stain': 'gpos100', 'end': 198700000, 'name': 'q31.3'}, {'start': 198700001, 'stain': 'gneg', 'end': 207200000, 'name': 'q32.1'}, {'start': 207200001, 'stain': 'gpos25', 'end': 211500000, 'name': 'q32.2'}, {'start': 211500001, 'stain': 'gneg', 'end': 214500000, 'name': 'q32.3'}, {'start': 214500001, 'stain': 'gpos100', 'end': 224100000, 'name': 'q41'}, {'start': 224100001, 'stain': 'gneg', 'end': 224600000, 'name': 'q42.11'}, {'start': 224600001, 'stain': 'gpos25', 'end': 227000000, 'name': 'q42.12'}, {'start': 227000001, 'stain': 'gneg', 'end': 230700000, 'name': 'q42.13'}, {'start': 230700001, 'stain': 'gpos50', 'end': 234700000, 'name': 'q42.2'}, {'start': 234700001, 'stain': 'gneg', 'end': 236600000, 'name': 'q42.3'}, {'start': 236600001, 'stain': 'gpos75', 'end': 243700000, 'name': 'q43'}, {'start': 243700001, 'stain': 'gneg', 'end': 249250621, 'name': 'q44'}], 'start': 1, 'isCircular': 0, 'size': 249250621}, {'end': 51304566, 'name': '22', 'cytobands': [{'start': 12200001, 'stain': 'acen', 'end': 14700000, 'name': 'p11.1'}, {'start': 8300001, 'stain': 'gvar', 'end': 12200000, 'name': 'p11.2'}, {'start': 3800001, 'stain': 'stalk', 'end': 8300000, 'name': 'p12'}, {'start': 1, 'stain': 'gvar', 'end': 3800000, 'name': 'p13'}, {'start': 14700001, 'stain': 'acen', 'end': 17900000, 'name': 'q11.1'}, {'start': 17900001, 'stain': 'gneg', 'end': 22200000, 'name': 'q11.21'}, {'start': 22200001, 'stain': 'gpos25', 'end': 23500000, 'name': 'q11.22'}, {'start': 23500001, 'stain': 'gneg', 'end': 25900000, 'name': 'q11.23'}, {'start': 25900001, 'stain': 'gpos50', 'end': 29600000, 'name': 'q12.1'}, {'start': 29600001, 'stain': 'gneg', 'end': 32200000, 'name': 'q12.2'}, {'start': 32200001, 'stain': 'gpos50', 'end': 37600000, 'name': 'q12.3'}, {'start': 37600001, 'stain': 'gneg', 'end': 41000000, 'name': 'q13.1'}, {'start': 41000001, 'stain': 'gpos50', 'end': 44200000, 'name': 'q13.2'}, {'start': 44200001, 'stain': 'gneg', 'end': 48400000, 'name': 'q13.31'}, {'start': 48400001, 'stain': 'gpos50', 'end': 49400000, 'name': 'q13.32'}, {'start': 49400001, 'stain': 'gneg', 'end': 51304566, 'name': 'q13.33'}], 'start': 1, 'isCircular': 0, 'size': 51304566}, {'end': 81195210, 'name': '17', 'cytobands': [{'start': 22200001, 'stain': 'acen', 'end': 24000000, 'name': 'p11.1'}, {'start': 16000001, 'stain': 'gneg', 'end': 22200000, 'name': 'p11.2'}, {'start': 10700001, 'stain': 'gpos75', 'end': 16000000, 'name': 'p12'}, {'start': 6500001, 'stain': 'gneg', 'end': 10700000, 'name': 'p13.1'}, {'start': 3300001, 'stain': 'gpos50', 'end': 6500000, 'name': 'p13.2'}, {'start': 1, 'stain': 'gneg', 'end': 3300000, 'name': 'p13.3'}, {'start': 24000001, 'stain': 'acen', 'end': 25800000, 'name': 'q11.1'}, {'start': 25800001, 'stain': 'gneg', 'end': 31800000, 'name': 'q11.2'}, {'start': 31800001, 'stain': 'gpos50', 'end': 38100000, 'name': 'q12'}, {'start': 38100001, 'stain': 'gneg', 'end': 38400000, 'name': 'q21.1'}, {'start': 38400001, 'stain': 'gpos25', 'end': 40900000, 'name': 'q21.2'}, {'start': 40900001, 'stain': 'gneg', 'end': 44900000, 'name': 'q21.31'}, {'start': 44900001, 'stain': 'gpos25', 'end': 47400000, 'name': 'q21.32'}, {'start': 47400001, 'stain': 'gneg', 'end': 50200000, 'name': 'q21.33'}, {'start': 50200001, 'stain': 'gpos75', 'end': 57600000, 'name': 'q22'}, {'start': 57600001, 'stain': 'gneg', 'end': 58300000, 'name': 'q23.1'}, {'start': 58300001, 'stain': 'gpos75', 'end': 61100000, 'name': 'q23.2'}, {'start': 61100001, 'stain': 'gneg', 'end': 62600000, 'name': 'q23.3'}, {'start': 62600001, 'stain': 'gpos50', 'end': 64200000, 'name': 'q24.1'}, {'start': 64200001, 'stain': 'gneg', 'end': 67100000, 'name': 'q24.2'}, {'start': 67100001, 'stain': 'gpos75', 'end': 70900000, 'name': 'q24.3'}, {'start': 70900001, 'stain': 'gneg', 'end': 74800000, 'name': 'q25.1'}, {'start': 74800001, 'stain': 'gpos25', 'end': 75300000, 'name': 'q25.2'}, {'start': 75300001, 'stain': 'gneg', 'end': 81195210, 'name': 'q25.3'}], 'start': 1, 'isCircular': 0, 'size': 81195210}, {'end': 243199373, 'name': '2', 'cytobands': [{'start': 90500001, 'stain': 'acen', 'end': 93300000, 'name': 'p11.1'}, {'start': 83300001, 'stain': 'gneg', 'end': 90500000, 'name': 'p11.2'}, {'start': 75000001, 'stain': 'gpos100', 'end': 83300000, 'name': 'p12'}, {'start': 73500001, 'stain': 'gneg', 'end': 75000000, 'name': 'p13.1'}, {'start': 71500001, 'stain': 'gpos50', 'end': 73500000, 'name': 'p13.2'}, {'start': 68600001, 'stain': 'gneg', 'end': 71500000, 'name': 'p13.3'}, {'start': 64100001, 'stain': 'gpos50', 'end': 68600000, 'name': 'p14'}, {'start': 61300001, 'stain': 'gneg', 'end': 64100000, 'name': 'p15'}, {'start': 55000001, 'stain': 'gpos100', 'end': 61300000, 'name': 'p16.1'}, {'start': 52900001, 'stain': 'gneg', 'end': 55000000, 'name': 'p16.2'}, {'start': 47800001, 'stain': 'gpos100', 'end': 52900000, 'name': 'p16.3'}, {'start': 41800001, 'stain': 'gneg', 'end': 47800000, 'name': 'p21'}, {'start': 38600001, 'stain': 'gpos50', 'end': 41800000, 'name': 'p22.1'}, {'start': 36600001, 'stain': 'gneg', 'end': 38600000, 'name': 'p22.2'}, {'start': 32100001, 'stain': 'gpos75', 'end': 36600000, 'name': 'p22.3'}, {'start': 30000001, 'stain': 'gneg', 'end': 32100000, 'name': 'p23.1'}, {'start': 27900001, 'stain': 'gpos25', 'end': 30000000, 'name': 'p23.2'}, {'start': 24000001, 'stain': 'gneg', 'end': 27900000, 'name': 'p23.3'}, {'start': 19200001, 'stain': 'gpos75', 'end': 24000000, 'name': 'p24.1'}, {'start': 16700001, 'stain': 'gneg', 'end': 19200000, 'name': 'p24.2'}, {'start': 12200001, 'stain': 'gpos75', 'end': 16700000, 'name': 'p24.3'}, {'start': 7100001, 'stain': 'gneg', 'end': 12200000, 'name': 'p25.1'}, {'start': 4400001, 'stain': 'gpos50', 'end': 7100000, 'name': 'p25.2'}, {'start': 1, 'stain': 'gneg', 'end': 4400000, 'name': 'p25.3'}, {'start': 93300001, 'stain': 'acen', 'end': 96800000, 'name': 'q11.1'}, {'start': 96800001, 'stain': 'gneg', 'end': 102700000, 'name': 'q11.2'}, {'start': 102700001, 'stain': 'gpos50', 'end': 106000000, 'name': 'q12.1'}, {'start': 106000001, 'stain': 'gneg', 'end': 107500000, 'name': 'q12.2'}, {'start': 107500001, 'stain': 'gpos25', 'end': 110200000, 'name': 'q12.3'}, {'start': 110200001, 'stain': 'gneg', 'end': 114400000, 'name': 'q13'}, {'start': 114400001, 'stain': 'gpos50', 'end': 118800000, 'name': 'q14.1'}, {'start': 118800001, 'stain': 'gneg', 'end': 122400000, 'name': 'q14.2'}, {'start': 122400001, 'stain': 'gpos50', 'end': 129900000, 'name': 'q14.3'}, {'start': 129900001, 'stain': 'gneg', 'end': 132500000, 'name': 'q21.1'}, {'start': 132500001, 'stain': 'gpos25', 'end': 135100000, 'name': 'q21.2'}, {'start': 135100001, 'stain': 'gneg', 'end': 136800000, 'name': 'q21.3'}, {'start': 136800001, 'stain': 'gpos100', 'end': 142200000, 'name': 'q22.1'}, {'start': 142200001, 'stain': 'gneg', 'end': 144100000, 'name': 'q22.2'}, {'start': 144100001, 'stain': 'gpos100', 'end': 148700000, 'name': 'q22.3'}, {'start': 148700001, 'stain': 'gneg', 'end': 149900000, 'name': 'q23.1'}, {'start': 149900001, 'stain': 'gpos25', 'end': 150500000, 'name': 'q23.2'}, {'start': 150500001, 'stain': 'gneg', 'end': 154900000, 'name': 'q23.3'}, {'start': 154900001, 'stain': 'gpos75', 'end': 159800000, 'name': 'q24.1'}, {'start': 159800001, 'stain': 'gneg', 'end': 163700000, 'name': 'q24.2'}, {'start': 163700001, 'stain': 'gpos75', 'end': 169700000, 'name': 'q24.3'}, {'start': 169700001, 'stain': 'gneg', 'end': 178000000, 'name': 'q31.1'}, {'start': 178000001, 'stain': 'gpos50', 'end': 180600000, 'name': 'q31.2'}, {'start': 180600001, 'stain': 'gneg', 'end': 183000000, 'name': 'q31.3'}, {'start': 183000001, 'stain': 'gpos75', 'end': 189400000, 'name': 'q32.1'}, {'start': 189400001, 'stain': 'gneg', 'end': 191900000, 'name': 'q32.2'}, {'start': 191900001, 'stain': 'gpos75', 'end': 197400000, 'name': 'q32.3'}, {'start': 197400001, 'stain': 'gneg', 'end': 203300000, 'name': 'q33.1'}, {'start': 203300001, 'stain': 'gpos50', 'end': 204900000, 'name': 'q33.2'}, {'start': 204900001, 'stain': 'gneg', 'end': 209000000, 'name': 'q33.3'}, {'start': 209000001, 'stain': 'gpos100', 'end': 215300000, 'name': 'q34'}, {'start': 215300001, 'stain': 'gneg', 'end': 221500000, 'name': 'q35'}, {'start': 221500001, 'stain': 'gpos75', 'end': 225200000, 'name': 'q36.1'}, {'start': 225200001, 'stain': 'gneg', 'end': 226100000, 'name': 'q36.2'}, {'start': 226100001, 'stain': 'gpos100', 'end': 231000000, 'name': 'q36.3'}, {'start': 231000001, 'stain': 'gneg', 'end': 235600000, 'name': 'q37.1'}, {'start': 235600001, 'stain': 'gpos50', 'end': 237300000, 'name': 'q37.2'}, {'start': 237300001, 'stain': 'gneg', 'end': 243199373, 'name': 'q37.3'}], 'start': 1, 'isCircular': 0, 'size': 243199373}, {'end': 10000, 'name': 'Y', 'cytobands': [{'start': 11600001, 'stain': 'acen', 'end': 12500000, 'name': 'p11.1'}, {'start': 3000001, 'stain': 'gneg', 'end': 11600000, 'name': 'p11.2'}, {'start': 2500001, 'stain': 'gpos50', 'end': 3000000, 'name': 'p11.31'}, {'start': 1, 'stain': 'gneg', 'end': 2500000, 'name': 'p11.32'}, {'start': 12500001, 'stain': 'acen', 'end': 13400000, 'name': 'q11.1'}, {'start': 13400001, 'stain': 'gneg', 'end': 15100000, 'name': 'q11.21'}, {'start': 15100001, 'stain': 'gpos50', 'end': 19800000, 'name': 'q11.221'}, {'start': 19800001, 'stain': 'gneg', 'end': 22100000, 'name': 'q11.222'}, {'start': 22100001, 'stain': 'gpos50', 'end': 26200000, 'name': 'q11.223'}, {'start': 26200001, 'stain': 'gneg', 'end': 28800000, 'name': 'q11.23'}, {'start': 28800001, 'stain': 'gvar', 'end': 59373566, 'name': 'q12'}], 'start': 1, 'isCircular': 0, 'size': 59373566}, {'end': 59034049, 'name': 'Y', 'cytobands': [{'start': 11600001, 'stain': 'acen', 'end': 12500000, 'name': 'p11.1'}, {'start': 3000001, 'stain': 'gneg', 'end': 11600000, 'name': 'p11.2'}, {'start': 2500001, 'stain': 'gpos50', 'end': 3000000, 'name': 'p11.31'}, {'start': 1, 'stain': 'gneg', 'end': 2500000, 'name': 'p11.32'}, {'start': 12500001, 'stain': 'acen', 'end': 13400000, 'name': 'q11.1'}, {'start': 13400001, 'stain': 'gneg', 'end': 15100000, 'name': 'q11.21'}, {'start': 15100001, 'stain': 'gpos50', 'end': 19800000, 'name': 'q11.221'}, {'start': 19800001, 'stain': 'gneg', 'end': 22100000, 'name': 'q11.222'}, {'start': 22100001, 'stain': 'gpos50', 'end': 26200000, 'name': 'q11.223'}, {'start': 26200001, 'stain': 'gneg', 'end': 28800000, 'name': 'q11.23'}, {'start': 28800001, 'stain': 'gvar', 'end': 59373566, 'name': 'q12'}], 'start': 2649521, 'isCircular': 0, 'size': 59373566}, {'end': 159138663, 'name': '7', 'cytobands': [{'start': 58000001, 'stain': 'acen', 'end': 59900000, 'name': 'p11.1'}, {'start': 54000001, 'stain': 'gneg', 'end': 58000000, 'name': 'p11.2'}, {'start': 50500001, 'stain': 'gpos75', 'end': 54000000, 'name': 'p12.1'}, {'start': 49000001, 'stain': 'gneg', 'end': 50500000, 'name': 'p12.2'}, {'start': 45400001, 'stain': 'gpos75', 'end': 49000000, 'name': 'p12.3'}, {'start': 43300001, 'stain': 'gneg', 'end': 45400000, 'name': 'p13'}, {'start': 37200001, 'stain': 'gpos75', 'end': 43300000, 'name': 'p14.1'}, {'start': 35000001, 'stain': 'gneg', 'end': 37200000, 'name': 'p14.2'}, {'start': 28800001, 'stain': 'gpos75', 'end': 35000000, 'name': 'p14.3'}, {'start': 28000001, 'stain': 'gneg', 'end': 28800000, 'name': 'p15.1'}, {'start': 25500001, 'stain': 'gpos50', 'end': 28000000, 'name': 'p15.2'}, {'start': 20900001, 'stain': 'gneg', 'end': 25500000, 'name': 'p15.3'}, {'start': 16500001, 'stain': 'gpos100', 'end': 20900000, 'name': 'p21.1'}, {'start': 13800001, 'stain': 'gneg', 'end': 16500000, 'name': 'p21.2'}, {'start': 7300001, 'stain': 'gpos100', 'end': 13800000, 'name': 'p21.3'}, {'start': 4500001, 'stain': 'gneg', 'end': 7300000, 'name': 'p22.1'}, {'start': 2800001, 'stain': 'gpos25', 'end': 4500000, 'name': 'p22.2'}, {'start': 1, 'stain': 'gneg', 'end': 2800000, 'name': 'p22.3'}, {'start': 59900001, 'stain': 'acen', 'end': 61700000, 'name': 'q11.1'}, {'start': 61700001, 'stain': 'gneg', 'end': 67000000, 'name': 'q11.21'}, {'start': 67000001, 'stain': 'gpos50', 'end': 72200000, 'name': 'q11.22'}, {'start': 72200001, 'stain': 'gneg', 'end': 77500000, 'name': 'q11.23'}, {'start': 77500001, 'stain': 'gpos100', 'end': 86400000, 'name': 'q21.11'}, {'start': 86400001, 'stain': 'gneg', 'end': 88200000, 'name': 'q21.12'}, {'start': 88200001, 'stain': 'gpos75', 'end': 91100000, 'name': 'q21.13'}, {'start': 91100001, 'stain': 'gneg', 'end': 92800000, 'name': 'q21.2'}, {'start': 92800001, 'stain': 'gpos75', 'end': 98000000, 'name': 'q21.3'}, {'start': 98000001, 'stain': 'gneg', 'end': 103800000, 'name': 'q22.1'}, {'start': 103800001, 'stain': 'gpos50', 'end': 104500000, 'name': 'q22.2'}, {'start': 104500001, 'stain': 'gneg', 'end': 107400000, 'name': 'q22.3'}, {'start': 107400001, 'stain': 'gpos75', 'end': 114600000, 'name': 'q31.1'}, {'start': 114600001, 'stain': 'gneg', 'end': 117400000, 'name': 'q31.2'}, {'start': 117400001, 'stain': 'gpos75', 'end': 121100000, 'name': 'q31.31'}, {'start': 121100001, 'stain': 'gneg', 'end': 123800000, 'name': 'q31.32'}, {'start': 123800001, 'stain': 'gpos75', 'end': 127100000, 'name': 'q31.33'}, {'start': 127100001, 'stain': 'gneg', 'end': 129200000, 'name': 'q32.1'}, {'start': 129200001, 'stain': 'gpos25', 'end': 130400000, 'name': 'q32.2'}, {'start': 130400001, 'stain': 'gneg', 'end': 132600000, 'name': 'q32.3'}, {'start': 132600001, 'stain': 'gpos50', 'end': 138200000, 'name': 'q33'}, {'start': 138200001, 'stain': 'gneg', 'end': 143100000, 'name': 'q34'}, {'start': 143100001, 'stain': 'gpos75', 'end': 147900000, 'name': 'q35'}, {'start': 147900001, 'stain': 'gneg', 'end': 152600000, 'name': 'q36.1'}, {'start': 152600001, 'stain': 'gpos25', 'end': 155100000, 'name': 'q36.2'}, {'start': 155100001, 'stain': 'gneg', 'end': 159138663, 'name': 'q36.3'}], 'start': 1, 'isCircular': 0, 'size': 159138663}, {'end': 48129895, 'name': '21', 'cytobands': [{'start': 10900001, 'stain': 'acen', 'end': 13200000, 'name': 'p11.1'}, {'start': 6800001, 'stain': 'gvar', 'end': 10900000, 'name': 'p11.2'}, {'start': 2800001, 'stain': 'stalk', 'end': 6800000, 'name': 'p12'}, {'start': 1, 'stain': 'gvar', 'end': 2800000, 'name': 'p13'}, {'start': 13200001, 'stain': 'acen', 'end': 14300000, 'name': 'q11.1'}, {'start': 14300001, 'stain': 'gneg', 'end': 16400000, 'name': 'q11.2'}, {'start': 16400001, 'stain': 'gpos100', 'end': 24000000, 'name': 'q21.1'}, {'start': 24000001, 'stain': 'gneg', 'end': 26800000, 'name': 'q21.2'}, {'start': 26800001, 'stain': 'gpos75', 'end': 31500000, 'name': 'q21.3'}, {'start': 31500001, 'stain': 'gneg', 'end': 35800000, 'name': 'q22.11'}, {'start': 35800001, 'stain': 'gpos50', 'end': 37800000, 'name': 'q22.12'}, {'start': 37800001, 'stain': 'gneg', 'end': 39700000, 'name': 'q22.13'}, {'start': 39700001, 'stain': 'gpos50', 'end': 42600000, 'name': 'q22.2'}, {'start': 42600001, 'stain': 'gneg', 'end': 48129895, 'name': 'q22.3'}], 'start': 1, 'isCircular': 0, 'size': 48129895}, {'end': 135006516, 'name': '11', 'cytobands': [{'start': 51600001, 'stain': 'acen', 'end': 53700000, 'name': 'p11.11'}, {'start': 48800001, 'stain': 'gpos75', 'end': 51600000, 'name': 'p11.12'}, {'start': 43500001, 'stain': 'gneg', 'end': 48800000, 'name': 'p11.2'}, {'start': 36400001, 'stain': 'gpos100', 'end': 43500000, 'name': 'p12'}, {'start': 31000001, 'stain': 'gneg', 'end': 36400000, 'name': 'p13'}, {'start': 27200001, 'stain': 'gpos75', 'end': 31000000, 'name': 'p14.1'}, {'start': 26100001, 'stain': 'gneg', 'end': 27200000, 'name': 'p14.2'}, {'start': 21700001, 'stain': 'gpos100', 'end': 26100000, 'name': 'p14.3'}, {'start': 16200001, 'stain': 'gneg', 'end': 21700000, 'name': 'p15.1'}, {'start': 12700001, 'stain': 'gpos50', 'end': 16200000, 'name': 'p15.2'}, {'start': 10700001, 'stain': 'gneg', 'end': 12700000, 'name': 'p15.3'}, {'start': 2800001, 'stain': 'gpos50', 'end': 10700000, 'name': 'p15.4'}, {'start': 1, 'stain': 'gneg', 'end': 2800000, 'name': 'p15.5'}, {'start': 53700001, 'stain': 'acen', 'end': 55700000, 'name': 'q11'}, {'start': 55700001, 'stain': 'gpos75', 'end': 59900000, 'name': 'q12.1'}, {'start': 59900001, 'stain': 'gneg', 'end': 61700000, 'name': 'q12.2'}, {'start': 61700001, 'stain': 'gpos25', 'end': 63400000, 'name': 'q12.3'}, {'start': 63400001, 'stain': 'gneg', 'end': 65900000, 'name': 'q13.1'}, {'start': 65900001, 'stain': 'gpos25', 'end': 68400000, 'name': 'q13.2'}, {'start': 68400001, 'stain': 'gneg', 'end': 70400000, 'name': 'q13.3'}, {'start': 70400001, 'stain': 'gpos50', 'end': 75200000, 'name': 'q13.4'}, {'start': 75200001, 'stain': 'gneg', 'end': 77100000, 'name': 'q13.5'}, {'start': 77100001, 'stain': 'gpos100', 'end': 85600000, 'name': 'q14.1'}, {'start': 85600001, 'stain': 'gneg', 'end': 88300000, 'name': 'q14.2'}, {'start': 88300001, 'stain': 'gpos100', 'end': 92800000, 'name': 'q14.3'}, {'start': 92800001, 'stain': 'gneg', 'end': 97200000, 'name': 'q21'}, {'start': 97200001, 'stain': 'gpos100', 'end': 102100000, 'name': 'q22.1'}, {'start': 102100001, 'stain': 'gneg', 'end': 102900000, 'name': 'q22.2'}, {'start': 102900001, 'stain': 'gpos100', 'end': 110400000, 'name': 'q22.3'}, {'start': 110400001, 'stain': 'gneg', 'end': 112500000, 'name': 'q23.1'}, {'start': 112500001, 'stain': 'gpos50', 'end': 114500000, 'name': 'q23.2'}, {'start': 114500001, 'stain': 'gneg', 'end': 121200000, 'name': 'q23.3'}, {'start': 121200001, 'stain': 'gpos50', 'end': 123900000, 'name': 'q24.1'}, {'start': 123900001, 'stain': 'gneg', 'end': 127800000, 'name': 'q24.2'}, {'start': 127800001, 'stain': 'gpos50', 'end': 130800000, 'name': 'q24.3'}, {'start': 130800001, 'stain': 'gneg', 'end': 135006516, 'name': 'q25'}], 'start': 1, 'isCircular': 0, 'size': 135006516}, {'end': 16569, 'name': 'MT', 'cytobands': [{'start': 1, 'stain': 'gneg', 'end': 16569, 'name': ''}], 'start': 1, 'isCircular': 0, 'size': 16569}], 'species': 'Homo sapiens'}
```
# genome_sequence

Chromosome sequences.

```
{
  "properties": {
    "_chunkIds": {
      "items": [
        {
          "type": "string"
        }
      ], 
      "type": "array"
    }, 
    "assembly": {
      "type": "string"
    }, 
    "chunkId": {
      "type": "string"
    }, 
    "end": {
      "type": "integer"
    }, 
    "sequence": {
      "type": "string"
    }, 
    "sequenceName": {
      "type": "string"
    }, 
    "sequenceType": {
      "type": "string"
    }, 
    "start": {
      "type": "integer"
    }
  }, 
  "type": "object"
}
```

Please, find below an example of a document stored in the gene collection. Tip: you can copy-paste the code below into a json editor to improve visualization (e.g. http://jsoneditoronline.org/):

```
{'end': 1999, 'sequence': 'NNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNN', '_chunkIds': ['1_0_2k'], 'chunkId': '1_0_2k', 'start': 1, 'sequenceName': '1', 'assembly': 'GRCh37', 'sequenceType': 'chromosome'}
```
# conservation

Conservation scores per genomic position, e.g. PhastCons, PhyloP.

```
{
  "properties": {
    "_chunkIds": {
      "items": [
        {
          "type": "string"
        }
      ], 
      "type": "array"
    }, 
    "chromosome": {
      "type": "string"
    }, 
    "chunkId": {
      "type": "integer"
    }, 
    "end": {
      "type": "integer"
    }, 
    "start": {
      "type": "integer"
    }, 
    "type": {
      "type": "string"
    }, 
    "values": {
      "items": [
        {
          "type": "number"
        }
      ], 
      "type": "array"
    }
  }, 
  "type": "object"
}
```

Please, find below an example of a document stored in the gene collection. Tip: you can copy-paste the code below into a json editor to improve visualization (e.g. http://jsoneditoronline.org/):

```
{'end': 2269999, '_chunkIds': ['8_1134_2k'], 'chunkId': 1134, 'start': 2269849, 'values': [0.006, 0.013, 0.018, 0.024, 0.028, 0.031, 0.033, 0.034, 0.035, 0.034, 0.032, 0.036, 0.038, 0.04, 0.041, 0.049, 0.055, 0.058, 0.06, 0.06, 0.057, 0.052, 0.054, 0.054, 0.052, 0.038, 0.03, 0.02, 0.006, 0.001, 0.001, 0.001, 0.0, 0.001, 0.001, 0.003, 0.004, 0.007, 0.008, 0.009, 0.009, 0.007, 0.007, 0.007, 0.008, 0.014, 0.017, 0.027, 0.035, 0.04, 0.043, 0.045, 0.045, 0.043, 0.04, 0.045, 0.048, 0.052, 0.054, 0.056, 0.058, 0.059, 0.059, 0.059, 0.055, 0.053, 0.051, 0.048, 0.044, 0.04, 0.035, 0.03, 0.031, 0.031, 0.031, 0.031, 0.03, 0.028, 0.026, 0.023, 0.026, 0.028, 0.03, 0.03, 0.03, 0.03, 0.029, 0.027, 0.024, 0.02, 0.016, 0.016, 0.016, 0.015, 0.014, 0.012, 0.009, 0.006, 0.006, 0.005, 0.003, 0.004, 0.004, 0.005, 0.006, 0.007, 0.007, 0.006, 0.005, 0.007, 0.007, 0.007, 0.007, 0.009, 0.01, 0.011, 0.011, 0.016, 0.02, 0.023, 0.025, 0.027, 0.028, 0.028, 0.028, 0.027, 0.025, 0.022, 0.019, 0.015, 0.011, 0.006, 0.004, 0.005, 0.005, 0.004, 0.006, 0.006, 0.007, 0.007, 0.009, 0.018, 0.026, 0.033, 0.039, 0.045, 0.05, 0.053, 0.057, 0.059], 'type': 'phastCons', 'chromosome': '8'}
```
# protein

Protein annotation from UniProt and InterPro.

```
{
  "properties": {
    "accession": {
      "items": [
        {
          "type": "string"
        }
      ], 
      "type": "array"
    }, 
    "comment": {
      "items": [
        {
          "properties": {
            "event": {
              "items": [], 
              "type": "array"
            }, 
            "evidence": {
              "items": [], 
              "type": "array"
            }, 
            "interactant": {
              "items": [], 
              "type": "array"
            }, 
            "isoform": {
              "items": [], 
              "type": "array"
            }, 
            "link": {
              "items": [], 
              "type": "array"
            }, 
            "location": {
              "items": [], 
              "type": "array"
            }, 
            "subcellularLocation": {
              "items": [], 
              "type": "array"
            }, 
            "text": {
              "properties": {
                "evidence": {
                  "items": [], 
                  "type": "array"
                }, 
                "value": {
                  "type": "string"
                }
              }, 
              "type": "object"
            }, 
            "type": {
              "type": "string"
            }
          }, 
          "type": "object"
        }
      ], 
      "type": "array"
    }, 
    "created": {
      "type": "integer"
    }, 
    "dataset": {
      "type": "string"
    }, 
    "dbReference": {
      "items": [
        {
          "properties": {
            "evidence": {
              "items": [], 
              "type": "array"
            }, 
            "id": {
              "type": "string"
            }, 
            "property": {
              "items": [
                {
                  "properties": {
                    "type": {
                      "type": "string"
                    }, 
                    "value": {
                      "type": "string"
                    }
                  }, 
                  "type": "object"
                }
              ], 
              "type": "array"
            }, 
            "type": {
              "type": "string"
            }
          }, 
          "type": "object"
        }
      ], 
      "type": "array"
    }, 
    "evidence": {
      "items": [], 
      "type": "array"
    }, 
    "feature": {
      "items": [
        {
          "properties": {
            "description": {
              "type": "string"
            }, 
            "evidence": {
              "items": [], 
              "type": "array"
            }, 
            "id": {
              "type": "string"
            }, 
            "location": {
              "properties": {
                "begin": {
                  "properties": {
                    "evidence": {
                      "items": [], 
                      "type": "array"
                    }, 
                    "position": {
                      "type": "integer"
                    }, 
                    "status": {
                      "type": "string"
                    }
                  }, 
                  "type": "object"
                }, 
                "end": {
                  "properties": {
                    "evidence": {
                      "items": [], 
                      "type": "array"
                    }, 
                    "position": {
                      "type": "integer"
                    }, 
                    "status": {
                      "type": "string"
                    }
                  }, 
                  "type": "object"
                }
              }, 
              "type": "object"
            }, 
            "type": {
              "type": "string"
            }, 
            "variation": {
              "items": [], 
              "type": "array"
            }
          }, 
          "type": "object"
        }
      ], 
      "type": "array"
    }, 
    "gene": {
      "items": [
        {
          "properties": {
            "name": {
              "items": [
                {
                  "properties": {
                    "evidence": {
                      "items": [], 
                      "type": "array"
                    }, 
                    "type": {
                      "type": "string"
                    }, 
                    "value": {
                      "type": "string"
                    }
                  }, 
                  "type": "object"
                }
              ], 
              "type": "array"
            }
          }, 
          "type": "object"
        }
      ], 
      "type": "array"
    }, 
    "geneLocation": {
      "items": [], 
      "type": "array"
    }, 
    "keyword": {
      "items": [
        {
          "properties": {
            "evidence": {
              "items": [], 
              "type": "array"
            }, 
            "id": {
              "type": "string"
            }, 
            "value": {
              "type": "string"
            }
          }, 
          "type": "object"
        }
      ], 
      "type": "array"
    }, 
    "modified": {
      "type": "integer"
    }, 
    "name": {
      "items": [
        {
          "type": "string"
        }
      ], 
      "type": "array"
    }, 
    "organism": {
      "properties": {
        "dbReference": {
          "items": [
            {
              "properties": {
                "evidence": {
                  "items": [], 
                  "type": "array"
                }, 
                "id": {
                  "type": "string"
                }, 
                "property": {
                  "items": [], 
                  "type": "array"
                }, 
                "type": {
                  "type": "string"
                }
              }, 
              "type": "object"
            }
          ], 
          "type": "array"
        }, 
        "evidence": {
          "items": [], 
          "type": "array"
        }, 
        "lineage": {
          "properties": {
            "taxon": {
              "items": [
                {
                  "type": "string"
                }
              ], 
              "type": "array"
            }
          }, 
          "type": "object"
        }, 
        "name": {
          "items": [
            {
              "properties": {
                "type": {
                  "type": "string"
                }, 
                "value": {
                  "type": "string"
                }
              }, 
              "type": "object"
            }
          ], 
          "type": "array"
        }
      }, 
      "type": "object"
    }, 
    "organismHost": {
      "items": [], 
      "type": "array"
    }, 
    "protein": {
      "properties": {
        "alternativeName": {
          "items": [
            {
              "properties": {
                "ecNumber": {
                  "items": [], 
                  "type": "array"
                }, 
                "fullName": {
                  "properties": {
                    "evidence": {
                      "items": [], 
                      "type": "array"
                    }, 
                    "value": {
                      "type": "string"
                    }
                  }, 
                  "type": "object"
                }, 
                "shortName": {
                  "items": [], 
                  "type": "array"
                }
              }, 
              "type": "object"
            }
          ], 
          "type": "array"
        }, 
        "cdAntigenName": {
          "items": [], 
          "type": "array"
        }, 
        "component": {
          "items": [], 
          "type": "array"
        }, 
        "domain": {
          "items": [], 
          "type": "array"
        }, 
        "innName": {
          "items": [], 
          "type": "array"
        }, 
        "recommendedName": {
          "properties": {
            "ecNumber": {
              "items": [], 
              "type": "array"
            }, 
            "fullName": {
              "properties": {
                "evidence": {
                  "items": [], 
                  "type": "array"
                }, 
                "value": {
                  "type": "string"
                }
              }, 
              "type": "object"
            }, 
            "shortName": {
              "items": [], 
              "type": "array"
            }
          }, 
          "type": "object"
        }, 
        "submittedName": {
          "items": [], 
          "type": "array"
        }
      }, 
      "type": "object"
    }, 
    "proteinExistence": {
      "properties": {
        "type": {
          "type": "string"
        }
      }, 
      "type": "object"
    }, 
    "reference": {
      "items": [
        {
          "properties": {
            "citation": {
              "properties": {
                "authorList": {
                  "properties": {
                    "consortiumOrPerson": {
                      "items": [
                        {
                          "properties": {
                            "name": {
                              "type": "string"
                            }
                          }, 
                          "type": "object"
                        }
                      ], 
                      "type": "array"
                    }
                  }, 
                  "type": "object"
                }, 
                "date": {
                  "type": "string"
                }, 
                "dbReference": {
                  "items": [
                    {
                      "properties": {
                        "evidence": {
                          "items": [], 
                          "type": "array"
                        }, 
                        "id": {
                          "type": "string"
                        }, 
                        "property": {
                          "items": [], 
                          "type": "array"
                        }, 
                        "type": {
                          "type": "string"
                        }
                      }, 
                      "type": "object"
                    }
                  ], 
                  "type": "array"
                }, 
                "first": {
                  "type": "string"
                }, 
                "last": {
                  "type": "string"
                }, 
                "name": {
                  "type": "string"
                }, 
                "title": {
                  "type": "string"
                }, 
                "type": {
                  "type": "string"
                }, 
                "volume": {
                  "type": "string"
                }
              }, 
              "type": "object"
            }, 
            "evidence": {
              "items": [], 
              "type": "array"
            }, 
            "key": {
              "type": "string"
            }, 
            "scope": {
              "items": [
                {
                  "type": "string"
                }
              ], 
              "type": "array"
            }
          }, 
          "type": "object"
        }
      ], 
      "type": "array"
    }, 
    "sequence": {
      "properties": {
        "checksum": {
          "type": "string"
        }, 
        "length": {
          "type": "integer"
        }, 
        "mass": {
          "type": "integer"
        }, 
        "modified": {
          "type": "integer"
        }, 
        "value": {
          "type": "string"
        }, 
        "version": {
          "type": "integer"
        }
      }, 
      "type": "object"
    }, 
    "version": {
      "type": "integer"
    }
  }, 
  "type": "object"
}
```

Please, find below an example of a document stored in the gene collection. Tip: you can copy-paste the code below into a json editor to improve visualization (e.g. http://jsoneditoronline.org/):

```
{'comment': [{'text': {'value': 'Product of a dubious gene prediction. Overlap the RAB4A locus.', 'evidence': []}, 'isoform': [], 'interactant': [], 'evidence': [], 'subcellularLocation': [], 'link': [], 'location': [], 'type': 'caution', 'event': []}], 'evidence': [], 'name': ['HRES1_HUMAN'], 'organismHost': [], 'sequence': {'checksum': '2D5FF7717B0E22E2', 'modified': 846806400000L, 'value': 'MRCAHAPAPRTRYPTRAPSGPRPPSRSQAQTPPRSVPRLRPRHRHPQDPRSPGPAPRHRRPPRPDPRAPPARASYRRFRTWPSATSWERRRLSPGHRALARGPPARLGGEGPGAGDRRREGPDRSPRQPPVLPAAAAQPDSSSAQAPGPSTLRPAATARRKRRWATRGPAHPAFARAHGEAGAGRVRTSARAGSTCAGWALWRCALRWAERQVGALGAESRFP', 'length': 223, 'version': 1, 'mass': 24343}, 'created': 1202169600000L, 'geneLocation': [], 'accession': ['P13985'], 'dbReference': [{'property': [{'type': 'protein sequence ID', 'value': 'CAA34646.1'}, {'type': 'molecule type', 'value': 'Genomic_DNA'}], 'type': 'EMBL', 'id': 'X16660', 'evidence': []}, {'property': [{'type': 'entry name', 'value': 'S06705'}], 'type': 'PIR', 'id': 'S06705', 'evidence': []}, {'property': [], 'type': 'PhosphoSite', 'id': 'P13985', 'evidence': []}, {'property': [], 'type': 'DMDM', 'id': '74739729', 'evidence': []}, {'property': [], 'type': 'PRIDE', 'id': 'P13985', 'evidence': []}, {'property': [], 'type': 'GeneCards', 'id': 'GC01U990083', 'evidence': []}, {'property': [{'type': 'gene designation', 'value': 'HRES1'}], 'type': 'HGNC', 'id': 'HGNC:5180', 'evidence': []}, {'property': [{'type': 'type', 'value': 'gene'}], 'type': 'MIM', 'id': '143025', 'evidence': []}, {'property': [], 'type': 'neXtProt', 'id': 'NX_P13985', 'evidence': []}, {'property': [], 'type': 'Genevestigator', 'id': 'P13985', 'evidence': []}], 'feature': [{'description': 'Putative HTLV-1-related endogenous sequence', 'variation': [], 'evidence': [], 'location': {'begin': {'status': 'certain', 'position': 1, 'evidence': []}, 'end': {'status': 'certain', 'position': 223, 'evidence': []}}, 'type': 'chain', 'id': 'PRO_0000317386'}], 'version': 47, 'keyword': [{'id': 'KW-0181', 'value': 'Complete proteome', 'evidence': []}, {'id': 'KW-1185', 'value': 'Reference proteome', 'evidence': []}], 'modified': 1390348800000L, 'dataset': 'Swiss-Prot', 'protein': {'domain': [], 'alternativeName': [{'fullName': {'value': 'p25', 'evidence': []}, 'shortName': [], 'ecNumber': []}], 'component': [], 'innName': [], 'cdAntigenName': [], 'recommendedName': {'fullName': {'value': 'Putative HTLV-1-related endogenous sequence', 'evidence': []}, 'shortName': [], 'ecNumber': []}, 'submittedName': []}, 'gene': [{'name': [{'type': 'primary', 'value': 'HRES1', 'evidence': []}]}], 'organism': {'lineage': {'taxon': ['Eukaryota', 'Metazoa', 'Chordata', 'Craniata', 'Vertebrata', 'Euteleostomi', 'Mammalia', 'Eutheria', 'Euarchontoglires', 'Primates', 'Haplorrhini', 'Catarrhini', 'Hominidae', 'Homo']}, 'name': [{'type': 'scientific', 'value': 'Homo sapiens'}, {'type': 'common', 'value': 'Human'}], 'dbReference': [{'property': [], 'type': 'NCBI Taxonomy', 'id': '9606', 'evidence': []}], 'evidence': []}, 'reference': [{'scope': ['NUCLEOTIDE SEQUENCE [GENOMIC DNA]'], 'citation': {'authorList': {'consortiumOrPerson': [{'name': 'Perl A.'}, {'name': 'Rosenblatt J.D.'}, {'name': 'Chen I.S.'}, {'name': 'DiVincenzo J.P.'}, {'name': 'Bever R.'}, {'name': 'Poiesz B.J.'}, {'name': 'Abraham G.N.'}]}, 'last': '6854', 'name': 'Nucleic Acids Res.', 'title': 'Detection and cloning of new HTLV-related endogenous sequences in man.', 'dbReference': [{'property': [], 'type': 'DOI', 'id': '10.1093/nar/17.17.6841', 'evidence': []}, {'property': [], 'type': 'PubMed', 'id': '2780312', 'evidence': []}], 'volume': '17', 'date': '1989', 'type': 'journal article', 'first': '6841'}, 'key': '1', 'evidence': []}], 'proteinExistence': {'type': 'uncertain'}}
```
# protein_functional_prediction

Variant effect prediction scores such as SIFT or Polyphen for each aminoacid change.

```
{
  "properties": {
    "aaPositions": {
      "properties": {
        "1": {
          "properties": {
            "A": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "C": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "D": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "E": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "F": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "G": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "H": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "I": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "K": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "L": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "M": {
              "properties": {
                "pe": {
                  "type": "null"
                }, 
                "ps": {
                  "type": "null"
                }
              }, 
              "type": "object"
            }, 
            "N": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "P": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "Q": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "R": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "S": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "T": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "V": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "W": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "Y": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }
          }, 
          "type": "object"
        }, 
        "2": {
          "properties": {
            "A": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "C": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "D": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "E": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "F": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "G": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "H": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "I": {
              "properties": {
                "pe": {
                  "type": "null"
                }, 
                "ps": {
                  "type": "null"
                }
              }, 
              "type": "object"
            }, 
            "K": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "L": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "M": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "N": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "P": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "Q": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "R": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "S": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "T": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "V": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "W": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "Y": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }
          }, 
          "type": "object"
        }, 
        "3": {
          "properties": {
            "A": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "C": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "D": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "E": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "F": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "G": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "H": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "I": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "K": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "L": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "M": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "N": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "P": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "Q": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "R": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "S": {
              "properties": {
                "pe": {
                  "type": "null"
                }, 
                "ps": {
                  "type": "null"
                }
              }, 
              "type": "object"
            }, 
            "T": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "V": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "W": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "Y": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }
          }, 
          "type": "object"
        }, 
        "4": {
          "properties": {
            "A": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "C": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "D": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "E": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "F": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "G": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "H": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "I": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "K": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "L": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "M": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "N": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "P": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "Q": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "R": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "S": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "T": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "V": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "W": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "Y": {
              "properties": {
                "pe": {
                  "type": "null"
                }, 
                "ps": {
                  "type": "null"
                }
              }, 
              "type": "object"
            }
          }, 
          "type": "object"
        }, 
        "5": {
          "properties": {
            "A": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "C": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "D": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "E": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "F": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "G": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "H": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "I": {
              "properties": {
                "pe": {
                  "type": "null"
                }, 
                "ps": {
                  "type": "null"
                }
              }, 
              "type": "object"
            }, 
            "K": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "L": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "M": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "N": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "P": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "Q": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "R": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "S": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "T": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "V": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "W": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }, 
            "Y": {
              "properties": {
                "pe": {
                  "type": "integer"
                }, 
                "ps": {
                  "type": "number"
                }
              }, 
              "type": "object"
            }
          }, 
          "type": "object"
        }
      }, 
      "type": "object"
    }, 
    "checksum": {
      "type": "string"
    }, 
    "size": {
      "type": "integer"
    }, 
    "transcriptId": {
      "type": "string"
    }
  }, 
  "type": "object"
}
```

Please, find below an example of a document stored in the gene collection. Tip: you can copy-paste the code below into a json editor to improve visualization (e.g. http://jsoneditoronline.org/):

```
{'size': 5, 'checksum': 'bbac0f119ec291d3260463db5c0aa0d9', 'aaPositions': {'1': {'A': {'ps': 0.644, 'pe': 1}, 'C': {'ps': 0.963, 'pe': 0}, 'E': {'ps': 0.669, 'pe': 1}, 'D': {'ps': 0.898, 'pe': 1}, 'G': {'ps': 0.792, 'pe': 1}, 'F': {'ps': 0.887, 'pe': 1}, 'I': {'ps': 0.78, 'pe': 1}, 'H': {'ps': 0.951, 'pe': 0}, 'K': {'ps': 0.472, 'pe': 1}, 'M': {'ps': None, 'pe': None}, 'L': {'ps': 0.415, 'pe': 2}, 'N': {'ps': 0.794, 'pe': 1}, 'Q': {'ps': 0.734, 'pe': 1}, 'P': {'ps': 0.928, 'pe': 0}, 'S': {'ps': 0.644, 'pe': 1}, 'R': {'ps': 0.039, 'pe': 2}, 'T': {'ps': 0.706, 'pe': 1}, 'W': {'ps': 0.983, 'pe': 0}, 'V': {'ps': 0.706, 'pe': 1}, 'Y': {'ps': 0.928, 'pe': 0}}, '3': {'A': {'ps': 0.659, 'pe': 1}, 'C': {'ps': 0.975, 'pe': 0}, 'E': {'ps': 0.808, 'pe': 1}, 'D': {'ps': 0.853, 'pe': 1}, 'G': {'ps': 0.792, 'pe': 1}, 'F': {'ps': 0.827, 'pe': 1}, 'I': {'ps': 0.906, 'pe': 1}, 'H': {'ps': 0.936, 'pe': 0}, 'K': {'ps': 0.808, 'pe': 1}, 'M': {'ps': 0.976, 'pe': 0}, 'L': {'ps': 0.685, 'pe': 1}, 'N': {'ps': 0.923, 'pe': 0}, 'Q': {'ps': 0.952, 'pe': 0}, 'P': {'ps': 0.058, 'pe': 2}, 'S': {'ps': None, 'pe': None}, 'R': {'ps': 0.93, 'pe': 0}, 'T': {'ps': 0.785, 'pe': 1}, 'W': {'ps': 0.976, 'pe': 0}, 'V': {'ps': 0.808, 'pe': 1}, 'Y': {'ps': 0.096, 'pe': 2}}, '2': {'A': {'ps': 0.994, 'pe': 0}, 'C': {'ps': 0.999, 'pe': 0}, 'E': {'ps': 0.999, 'pe': 0}, 'D': {'ps': 0.999, 'pe': 0}, 'G': {'ps': 0.998, 'pe': 0}, 'F': {'ps': 0.998, 'pe': 0}, 'I': {'ps': None, 'pe': None}, 'H': {'ps': 0.999, 'pe': 0}, 'K': {'ps': 0.999, 'pe': 0}, 'M': {'ps': 0.999, 'pe': 0}, 'L': {'ps': 0.986, 'pe': 0}, 'N': {'ps': 0.999, 'pe': 0}, 'Q': {'ps': 0.999, 'pe': 0}, 'P': {'ps': 0.999, 'pe': 0}, 'S': {'ps': 0.998, 'pe': 0}, 'R': {'ps': 0.999, 'pe': 0}, 'T': {'ps': 0.997, 'pe': 0}, 'W': {'ps': 0.999, 'pe': 0}, 'V': {'ps': 0.986, 'pe': 0}, 'Y': {'ps': 0.999, 'pe': 0}}, '5': {'A': {'ps': 0.792, 'pe': 1}, 'C': {'ps': 0.982, 'pe': 0}, 'E': {'ps': 0.976, 'pe': 0}, 'D': {'ps': 0.976, 'pe': 0}, 'G': {'ps': 0.965, 'pe': 0}, 'F': {'ps': 0.904, 'pe': 1}, 'I': {'ps': None, 'pe': None}, 'H': {'ps': 0.982, 'pe': 0}, 'K': {'ps': 0.949, 'pe': 0}, 'M': {'ps': 0.951, 'pe': 0}, 'L': {'ps': 0.078, 'pe': 2}, 'N': {'ps': 0.975, 'pe': 0}, 'Q': {'ps': 0.976, 'pe': 0}, 'P': {'ps': 0.976, 'pe': 0}, 'S': {'ps': 0.963, 'pe': 0}, 'R': {'ps': 0.976, 'pe': 0}, 'T': {'ps': 0.915, 'pe': 0}, 'W': {'ps': 0.982, 'pe': 0}, 'V': {'ps': 0.437, 'pe': 2}, 'Y': {'ps': 0.976, 'pe': 0}}, '4': {'A': {'ps': 0.955, 'pe': 0}, 'C': {'ps': 0.99, 'pe': 0}, 'E': {'ps': 0.981, 'pe': 0}, 'D': {'ps': 0.987, 'pe': 0}, 'G': {'ps': 0.972, 'pe': 0}, 'F': {'ps': 0.78, 'pe': 1}, 'I': {'ps': 0.972, 'pe': 0}, 'H': {'ps': 0.987, 'pe': 0}, 'K': {'ps': 0.981, 'pe': 0}, 'M': {'ps': 0.99, 'pe': 0}, 'L': {'ps': 0.889, 'pe': 1}, 'N': {'ps': 0.987, 'pe': 0}, 'Q': {'ps': 0.987, 'pe': 0}, 'P': {'ps': 0.987, 'pe': 0}, 'S': {'ps': 0.98, 'pe': 0}, 'R': {'ps': 0.987, 'pe': 0}, 'T': {'ps': 0.981, 'pe': 0}, 'W': {'ps': 0.219, 'pe': 2}, 'V': {'ps': 0.955, 'pe': 0}, 'Y': {'ps': None, 'pe': None}}}, 'transcriptId': 'ENST00000430747'}
```
# protein_protein_interaction

PPI data from Intact.

```
{
  "properties": {
    "authors": {
      "items": [
        {
          "type": "string"
        }
      ], 
      "type": "array"
    }, 
    "detectionMethod": {
      "items": [
        {
          "properties": {
            "name": {
              "type": "string"
            }, 
            "psimi": {
              "type": "string"
            }
          }, 
          "type": "object"
        }
      ], 
      "type": "array"
    }, 
    "interactorA": {
      "properties": {
        "biologicalRole": {
          "items": [
            {
              "properties": {
                "name": {
                  "type": "string"
                }, 
                "psimi": {
                  "type": "string"
                }
              }, 
              "type": "object"
            }
          ], 
          "type": "array"
        }, 
        "dbName": {
          "type": "string"
        }, 
        "id": {
          "type": "string"
        }, 
        "moleculeType": {
          "properties": {
            "name": {
              "type": "string"
            }, 
            "psimi": {
              "type": "string"
            }
          }, 
          "type": "object"
        }, 
        "xrefs": {
          "items": [
            {
              "properties": {
                "dbName": {
                  "type": "string"
                }, 
                "description": {
                  "type": "string"
                }, 
                "id": {
                  "type": "string"
                }
              }, 
              "type": "object"
            }
          ], 
          "type": "array"
        }
      }, 
      "type": "object"
    }, 
    "interactorB": {
      "properties": {
        "biologicalRole": {
          "items": [
            {
              "properties": {
                "name": {
                  "type": "string"
                }, 
                "psimi": {
                  "type": "string"
                }
              }, 
              "type": "object"
            }
          ], 
          "type": "array"
        }, 
        "dbName": {
          "type": "string"
        }, 
        "id": {
          "type": "string"
        }, 
        "moleculeType": {
          "properties": {
            "name": {
              "type": "string"
            }, 
            "psimi": {
              "type": "string"
            }
          }, 
          "type": "object"
        }, 
        "xrefs": {
          "items": [
            {
              "properties": {
                "dbName": {
                  "type": "string"
                }, 
                "description": {
                  "type": "string"
                }, 
                "id": {
                  "type": "string"
                }
              }, 
              "type": "object"
            }
          ], 
          "type": "array"
        }
      }, 
      "type": "object"
    }, 
    "pubmed": {
      "type": "string"
    }, 
    "score": {
      "items": [
        {
          "properties": {
            "score": {
              "type": "number"
            }, 
            "type": {
              "type": "string"
            }
          }, 
          "type": "object"
        }
      ], 
      "type": "array"
    }, 
    "source": {
      "items": [
        {
          "properties": {
            "name": {
              "type": "string"
            }, 
            "psimi": {
              "type": "string"
            }
          }, 
          "type": "object"
        }
      ], 
      "type": "array"
    }, 
    "status": {
      "type": "string"
    }, 
    "type": {
      "items": [
        {
          "properties": {
            "name": {
              "type": "string"
            }, 
            "psimi": {
              "type": "string"
            }
          }, 
          "type": "object"
        }
      ], 
      "type": "array"
    }, 
    "xrefs": {
      "items": [
        {
          "properties": {
            "dbName": {
              "type": "string"
            }, 
            "id": {
              "type": "string"
            }
          }, 
          "type": "object"
        }
      ], 
      "type": "array"
    }
  }, 
  "type": "object"
}
```

Please, find below an example of a document stored in the gene collection. Tip: you can copy-paste the code below into a json editor to improve visualization (e.g. http://jsoneditoronline.org/):

```
{'status': 'curated', 'xrefs': [{'id': 'MINT-5214823', 'dbName': 'mint'}, {'id': 'EBI-495141', 'dbName': 'intact'}], 'detectionMethod': [{'psimi': 'MI:0030', 'name': 'cross-linking study'}], 'pubmed': '11717445', 'interactorA': {'moleculeType': {'psimi': 'MI:0326', 'name': 'protein'}, 'biologicalRole': [{'psimi': 'MI:0499', 'name': 'unspecified role'}], 'xrefs': [{'id': 'Q92851-3', 'dbName': 'uniprotkb'}, {'id': 'EBI-495122', 'dbName': 'intact'}, {'id': 'q92851-3', 'dbName': 'display_long'}, {'id': '10-C', 'dbName': 'isoform synonym'}, {'id': 'CASP10', 'dbName': 'gene name'}, {'id': 'CASP10', 'dbName': 'display_short'}, {'id': 'MCH4', 'dbName': 'gene name synonym'}, {'id': 'Apoptotic protease Mch-4', 'dbName': 'gene name synonym'}, {'id': 'FAS-associated death domain protein interleukin-1B-converting enzyme 2', 'dbName': 'gene name synonym'}, {'id': 'ICE-like apoptotic protease 4', 'dbName': 'gene name synonym'}, {'description': 'caspa_human', 'id': 'EBI-495095', 'dbName': 'intact'}], 'id': 'Q92851-3', 'dbName': 'uniprotkb'}, 'interactorB': {'moleculeType': {'psimi': 'MI:0326', 'name': 'protein'}, 'biologicalRole': [{'psimi': 'MI:0499', 'name': 'unspecified role'}], 'xrefs': [{'id': 'Q92851-3', 'dbName': 'uniprotkb'}, {'id': 'EBI-495122', 'dbName': 'intact'}, {'id': 'q92851-3', 'dbName': 'display_long'}, {'id': '10-C', 'dbName': 'isoform synonym'}, {'id': 'CASP10', 'dbName': 'gene name'}, {'id': 'CASP10', 'dbName': 'display_short'}, {'id': 'MCH4', 'dbName': 'gene name synonym'}, {'id': 'Apoptotic protease Mch-4', 'dbName': 'gene name synonym'}, {'id': 'FAS-associated death domain protein interleukin-1B-converting enzyme 2', 'dbName': 'gene name synonym'}, {'id': 'ICE-like apoptotic protease 4', 'dbName': 'gene name synonym'}, {'description': 'caspa_human', 'id': 'EBI-495095', 'dbName': 'intact'}], 'id': 'Q92851-3', 'dbName': 'uniprotkb'}, 'score': [{'score': 0.4, 'type': 'intact-miscore'}], 'source': [{'psimi': 'MI:0471', 'name': 'MINT'}], 'authors': ['Wang et al. (2001)'], 'type': [{'psimi': 'MI:0915', 'name': 'physical association'}]}
```
# regulatory_region

Regulatory annotation.

```
{
  "properties": {
    "_chunkIds": {
      "items": [
        {
          "type": "string"
        }
      ], 
      "type": "array"
    }, 
    "alias": {
      "type": "string"
    }, 
    "cellTypes": {
      "items": [
        {
          "type": "string"
        }
      ], 
      "type": "array"
    }, 
    "chromosome": {
      "type": "string"
    }, 
    "chunkIds": {
      "items": [
        {
          "type": "string"
        }
      ], 
      "type": "array"
    }, 
    "end": {
      "type": "integer"
    }, 
    "featureClass": {
      "type": "string"
    }, 
    "featureType": {
      "type": "string"
    }, 
    "frame": {
      "type": "string"
    }, 
    "name": {
      "type": "string"
    }, 
    "score": {
      "type": "string"
    }, 
    "source": {
      "type": "string"
    }, 
    "start": {
      "type": "integer"
    }, 
    "strand": {
      "type": "string"
    }
  }, 
  "type": "object"
}
```

Please, find below an example of a document stored in the gene collection. Tip: you can copy-paste the code below into a json editor to improve visualization (e.g. http://jsoneditoronline.org/):

```
{'alias': 'HUVEC_CTCF_ENCODE_Uw_SWEMBL_R015', 'featureType': 'TF_binding_site', 'chunkIds': ['19_133_2k'], 'end': 267744, 'name': 'CTCF', 'start': 267159, 'frame': '.', '_chunkIds': ['19_133_2k'], 'cellTypes': ['HUVEC'], 'source': 'SWEmbl_R015', 'score': '.', 'strand': '.', 'featureClass': 'Transcription Factor', 'chromosome': '19'}
```
# variation

Genomic variant data from ENSEMBL variation. Includes CellBase variant annotation and population frequenciesfrom ExAC, 1K genomes phase 1 and 3, GoNL, UK10K, etc.

```
{
  "properties": {
    "alleleString": {
      "type": "string"
    }, 
    "alternate": {
      "type": "string"
    }, 
    "ancestralAllele": {
      "type": "string"
    }, 
    "chromosome": {
      "type": "string"
    }, 
    "chunkIds": {
      "items": [
        {
          "type": "string"
        }
      ], 
      "type": "array"
    }, 
    "consequenceTypes": {
      "items": [
        {
          "type": "string"
        }
      ], 
      "type": "array"
    }, 
    "displayConsequenceType": {
      "type": "string"
    }, 
    "end": {
      "type": "integer"
    }, 
    "evidence": {
      "type": "string"
    }, 
    "id": {
      "type": "string"
    }, 
    "minorAllele": {
      "type": "string"
    }, 
    "minorAlleleFreq": {
      "type": "string"
    }, 
    "phenotype": {
      "type": "null"
    }, 
    "populationFrequencies": {
      "items": [], 
      "type": "array"
    }, 
    "reference": {
      "type": "string"
    }, 
    "samples": {
      "type": "null"
    }, 
    "start": {
      "type": "integer"
    }, 
    "strand": {
      "type": "string"
    }, 
    "transcriptVariations": {
      "items": [
        {
          "properties": {
            "alleleString": {
              "type": "string"
            }, 
            "cdnaEnd": {
              "type": "integer"
            }, 
            "cdnaStart": {
              "type": "integer"
            }, 
            "cdsEnd": {
              "type": "integer"
            }, 
            "cdsStart": {
              "type": "integer"
            }, 
            "codonAlleleString": {
              "type": "string"
            }, 
            "consequenceTypes": {
              "items": [
                {
                  "type": "string"
                }
              ], 
              "type": "array"
            }, 
            "distanceToTranscript": {
              "type": "integer"
            }, 
            "hgvsGenomic": {
              "type": "string"
            }, 
            "hgvsProtein": {
              "type": "string"
            }, 
            "hgvsTranscript": {
              "type": "string"
            }, 
            "peptideAlleleString": {
              "type": "string"
            }, 
            "polyphenPrediction": {
              "type": "string"
            }, 
            "polyphenScore": {
              "type": "number"
            }, 
            "siftPrediction": {
              "type": "string"
            }, 
            "siftScore": {
              "type": "number"
            }, 
            "somatic": {
              "type": "string"
            }, 
            "transcriptId": {
              "type": "string"
            }, 
            "translationEnd": {
              "type": "integer"
            }, 
            "translationStart": {
              "type": "integer"
            }
          }, 
          "type": "object"
        }
      ], 
      "type": "array"
    }, 
    "type": {
      "type": "string"
    }, 
    "validationStatus": {
      "type": "string"
    }, 
    "xrefs": {
      "items": [
        {
          "properties": {
            "crossReference": {
              "type": "string"
            }, 
            "dataBase": {
              "type": "string"
            }, 
            "version": {
              "type": "string"
            }
          }, 
          "type": "object"
        }
      ], 
      "type": "array"
    }
  }, 
  "type": "object"
}
```

Please, find below an example of a document stored in the gene collection. Tip: you can copy-paste the code below into a json editor to improve visualization (e.g. http://jsoneditoronline.org/):

```
{'reference': 'A', 'validationStatus': '', 'evidence': 'Multiple_observations', 'populationFrequencies': [], 'displayConsequenceType': 'intron_variant', 'id': 'rs600183', 'chromosome': 'HSCHR19LRC_PGF2_CTG1', 'end': 54989681, 'alternate': 'G', 'minorAllele': '', 'start': 54989681, 'consequenceTypes': ['intron_variant'], 'phenotype': None, 'samples': None, 'type': 'SNV', 'xrefs': [{'crossReference': 'rs2364439', 'version': '138', 'dataBase': 'Archive dbSNP'}], 'ancestralAllele': '', 'alleleString': 'A/G', 'strand': '1', 'chunkIds': ['HSCHR19LRC_PGF2_CTG1_10997_5k'], 'transcriptVariations': [{'siftScore': 0.0, 'cdnaStart': 0, 'codonAlleleString': '', 'transcriptId': 'ENST00000576413', 'translationStart': 0, 'hgvsProtein': '', 'cdsEnd': 0, 'cdnaEnd': 0, 'somatic': '0', 'distanceToTranscript': 10278, 'consequenceTypes': ['intron_variant'], 'peptideAlleleString': '', 'translationEnd': 0, 'cdsStart': 0, 'polyphenPrediction': '', 'hgvsTranscript': 'ENST00000576413.1:c.35-4618G>A', 'hgvsGenomic': '', 'alleleString': 'G/A', 'polyphenScore': 0.0, 'siftPrediction': ''}, {'siftScore': 0.0, 'cdnaStart': 0, 'codonAlleleString': '', 'transcriptId': 'ENST00000573202', 'translationStart': 0, 'hgvsProtein': '', 'cdsEnd': 0, 'cdnaEnd': 0, 'somatic': '0', 'distanceToTranscript': 9986, 'consequenceTypes': ['intron_variant'], 'peptideAlleleString': '', 'translationEnd': 0, 'cdsStart': 0, 'polyphenPrediction': '', 'hgvsTranscript': 'ENST00000573202.1:c.356-7090G>A', 'hgvsGenomic': '', 'alleleString': 'G/A', 'polyphenScore': 0.0, 'siftPrediction': ''}, {'siftScore': 0.0, 'cdnaStart': 0, 'codonAlleleString': '', 'transcriptId': 'ENST00000575687', 'translationStart': 0, 'hgvsProtein': '', 'cdsEnd': 0, 'cdnaEnd': 0, 'somatic': '0', 'distanceToTranscript': 1768, 'consequenceTypes': ['intron_variant'], 'peptideAlleleString': '', 'translationEnd': 0, 'cdsStart': 0, 'polyphenPrediction': '', 'hgvsTranscript': 'ENST00000575687.2:c.929-482G>A', 'hgvsGenomic': '', 'alleleString': 'G/A', 'polyphenScore': 0.0, 'siftPrediction': ''}, {'siftScore': 0.0, 'cdnaStart': 0, 'codonAlleleString': '', 'transcriptId': 'ENST00000572500', 'translationStart': 0, 'hgvsProtein': '', 'cdsEnd': 0, 'cdnaEnd': 0, 'somatic': '0', 'distanceToTranscript': 1768, 'consequenceTypes': ['intron_variant'], 'peptideAlleleString': '', 'translationEnd': 0, 'cdsStart': 0, 'polyphenPrediction': '', 'hgvsTranscript': 'ENST00000572500.2:c.*296-482G>A', 'hgvsGenomic': '', 'alleleString': 'G/A', 'polyphenScore': 0.0, 'siftPrediction': ''}], 'minorAlleleFreq': ''}
```
# clinical

Clinical variants from databases such as ClinVar, COSMIC or GWAS catalog.

```
{
  "properties": {
    "accessionNumber": {
      "type": "string"
    }, 
    "age": {
      "type": "number"
    }, 
    "alternate": {
      "type": "string"
    }, 
    "chromosome": {
      "type": "string"
    }, 
    "comments": {
      "type": "string"
    }, 
    "end": {
      "type": "integer"
    }, 
    "geneCDSLength": {
      "type": "integer"
    }, 
    "geneName": {
      "type": "string"
    }, 
    "genomeWideScreen": {
      "type": "string"
    }, 
    "hgncId": {
      "type": "string"
    }, 
    "histologySubtype": {
      "type": "string"
    }, 
    "idSample": {
      "type": "string"
    }, 
    "idStudy": {
      "type": "integer"
    }, 
    "id_tumour": {
      "type": "string"
    }, 
    "mutationAA": {
      "type": "string"
    }, 
    "mutationCDS": {
      "type": "string"
    }, 
    "mutationDescription": {
      "type": "string"
    }, 
    "mutationGRCh37GenomePosition": {
      "type": "string"
    }, 
    "mutationGRCh37Strand": {
      "type": "string"
    }, 
    "mutationID": {
      "type": "string"
    }, 
    "mutationSomaticStatus": {
      "type": "string"
    }, 
    "mutationZygosity": {
      "type": "string"
    }, 
    "primaryHistology": {
      "type": "string"
    }, 
    "primarySite": {
      "type": "string"
    }, 
    "reference": {
      "type": "string"
    }, 
    "sampleName": {
      "type": "string"
    }, 
    "sampleSource": {
      "type": "string"
    }, 
    "siteSubtype": {
      "type": "string"
    }, 
    "snp": {
      "type": "boolean"
    }, 
    "start": {
      "type": "integer"
    }, 
    "tumourOrigin": {
      "type": "string"
    }
  }, 
  "type": "object"
}
```

Please, find below an example of a document stored in the gene collection. Tip: you can copy-paste the code below into a json editor to improve visualization (e.g. http://jsoneditoronline.org/):

```
{'histologySubtype': 'adenocarcinoma', 'reference': 'A', 'mutationGRCh37Strand': '-', 'comments': 'Stage:IIA', 'hgncId': '11548', 'sampleSource': 'NS', 'chromosome': 'X', 'geneName': 'TAF7L', 'end': 100531072, 'alternate': 'G', 'tumourOrigin': 'NS', 'id_tumour': '1566056', 'start': 100531072, 'primarySite': 'large_intestine', 'siteSubtype': 'colon', 'geneCDSLength': 1389, 'genomeWideScreen': 'y', 'primaryHistology': 'carcinoma', 'mutationGRCh37GenomePosition': '23:100531072-100531072', 'idStudy': 376, 'sampleName': 'TCGA-D5-6930-01', 'mutationCDS': 'c.1200A>G', 'snp': False, 'age': 67.0, 'idSample': '1651269', 'accessionNumber': 'ENST00000372907', 'mutationAA': 'p.K400K', 'mutationDescription': 'Substitution - coding silent', 'mutationSomaticStatus': 'Reported in another cancer sample as somatic', 'mutationID': '25490', 'mutationZygosity': 'het'}
```