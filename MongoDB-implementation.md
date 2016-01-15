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

MongoDB is by definition schema-less, although documents stored under the same collection will obviously tend to have the same structure. Indexes design is based on expected most frequent queries. 

Please find below collection schemas and examples of documents stored in each collection:

* [gene](MongoDB-implementation#gene)
* [genome_info](MongoDB-implementation#genome-info)
* [genome_sequence](MongoDB-implementation#genome_sequence)
* [conservation](MongoDB-implementation#conservation)
* [protein](MongoDB-implementation#protein)
* [protein_functional_prediction](MongoDB-implementation#protein_functional_prediction)
* [protein_protein_interaction](MongoDB-implementation#protein_protein_interaction)
* [regulatory_region](MongoDB-implementation#regulatory_region)
* [variation](MongoDB-implementation#variation)
* [clinical](MongoDB-implementation#clinical)


# Gene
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
          "required": [
            "experimentId", 
            "experimentalFactor", 
            "expression", 
            "factorValue", 
            "geneName", 
            "pvalue", 
            "technologyPlatform"
          ], 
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
                  "required": [
                    "cdnaCodingEnd", 
                    "cdnaCodingStart", 
                    "cdsEnd", 
                    "cdsStart", 
                    "chromosome", 
                    "end", 
                    "exonNumber", 
                    "genomicCodingEnd", 
                    "genomicCodingStart", 
                    "id", 
                    "phase", 
                    "sequence", 
                    "start", 
                    "strand"
                  ], 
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
                  "required": [
                    "dbDisplayName", 
                    "dbName", 
                    "id"
                  ], 
                  "type": "object"
                }
              ], 
              "type": "array"
            }
          }, 
          "required": [
            "biotype", 
            "cDnaSequence", 
            "cdnaCodingEnd", 
            "cdnaCodingStart", 
            "cdsLength", 
            "chromosome", 
            "end", 
            "exons", 
            "genomicCodingEnd", 
            "genomicCodingStart", 
            "id", 
            "name", 
            "start", 
            "status", 
            "strand", 
            "xrefs"
          ], 
          "type": "object"
        }
      ], 
      "type": "array"
    }
  }, 
  "required": [
    "_chunkIds", 
    "biotype", 
    "chromosome", 
    "description", 
    "end", 
    "expressionValues", 
    "id", 
    "name", 
    "source", 
    "start", 
    "status", 
    "strand", 
    "transcripts"
  ], 
  "type": "object"
}
```

Please, find below an example of a document stored in the _gene_ collection. Tip: you can copy-paste the code below into a json editor to improve visualization (e.g. http://jsoneditoronline.org/):

```
{u'status': u'KNOWN', u'end': 31381608, u'name': u'SDC3', u'source': u'Ensembl', u'strand': u'-', u'_chunkIds': [u'1_6268_5k', u'1_6269_5k', u'1_6270_5k', u'1_6271_5k', u'1_6272_5k', u'1_6273_5k', u'1_6274_5k', u'1_6275_5k', u'1_6276_5k'], u'start': 31342314, u'biotype': u'protein_coding', u'expressionValues': [{u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-MTAB-37', u'factorValue': u'placenta', u'expression': u'DOWN', u'pvalue': 0.0051201354}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-MTAB-37', u'factorValue': u'lung', u'expression': u'UP', u'pvalue': 0.043737635}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-MTAB-37', u'factorValue': u'pancreas', u'expression': u'DOWN', u'pvalue': 0.020176584}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-MTAB-37', u'factorValue': u'pharynx', u'expression': u'DOWN', u'pvalue': 0.046227384}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-MTAB-37', u'factorValue': u'skin', u'expression': u'UP', u'pvalue': 6.5437167e-10}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-MTAB-37', u'factorValue': u'uterus', u'expression': u'UP', u'pvalue': 0.0001408416}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-6573', u'factorValue': u'placenta', u'expression': u'DOWN', u'pvalue': 0.018525625}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-6573', u'factorValue': u'decidua', u'expression': u'UP', u'pvalue': 0.001570094}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-17539', u'factorValue': u'skin', u'expression': u'DOWN', u'pvalue': 0.032277983}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-7307', u'factorValue': u'trigeminal ganglion', u'expression': u'UP', u'pvalue': 2.354071e-07}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-7307', u'factorValue': u'thymus', u'expression': u'DOWN', u'pvalue': 0.000259607}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-7307', u'factorValue': u'parietal lobe', u'expression': u'UP', u'pvalue': 8.658513e-06}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-7307', u'factorValue': u'pancreas', u'expression': u'DOWN', u'pvalue': 0.0071172626}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-7307', u'factorValue': u'corpus callosum', u'expression': u'UP', u'pvalue': 2.0975715e-05}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-7307', u'factorValue': u'subthalamic nucleus', u'expression': u'UP', u'pvalue': 7.806487e-09}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-7307', u'factorValue': u'midbrain', u'expression': u'UP', u'pvalue': 8.140746e-05}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-7307', u'factorValue': u'dorsal root ganglion', u'expression': u'UP', u'pvalue'
: 9.337685e-06}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-7307', u'factorValue': u'pituitary gland', u'expression': u'DOWN', u'pvalue': 0.0077369753}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-7307', u'factorValue': u'testis', u'expression': u'DOWN', u'pvalue': 3.08037e-17}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-7307', u'factorValue': u'spleen', u'expression': u'UP', u'pvalue': 0.00036590616}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-7307', u'factorValue': u'hypothalamus', u'expression': u'UP', u'pvalue': 1.4975546e-15}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-7307', u'factorValue': u'medulla', u'expression': u'UP', u'pvalue': 3.9396928e-13}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-7307', u'factorValue': u'myometrium', u'expression': u'UP', u'pvalue': 8.5559164e-11}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-7307', u'factorValue': u'thalamus', u'expression': u'UP', u'pvalue': 3.9065245e-08}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-7307', u'factorValue': u'skeletal muscle', u'expression': u'DOWN', u'pvalue': 1.6489518e-07}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-7307', u'factorValue': u'cerebral cortex', u'expression': u'UP', u'pvalue': 2.6040384e-06}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-7307', u'factorValue': u'bone marrow', u'expression': u'DOWN', u'pvalue': 1.7366887e-05}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-7307', u'factorValue': u'occipital lobe', u'expression': u'UP', u'pvalue': 7.936557e-05}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-7307', u'factorValue': u'spinal cord', u'expression': u'UP', u'pvalue': 4.0106204e-20}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-7307', u'factorValue': u'jejunum', u'expression': u'DOWN', u'pvalue': 0.014048714}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-7307', u'factorValue': u'hippocampus', u'expression': u'UP', u'pvalue': 1.353011e-06}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-7307', u'factorValue': u'thyroid gland', u'expression': u'DOWN', u'pvalue': 0.020842}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-7307', u'factorValue': u'salivary gland', u'expression': u'DOWN', u'pvalue': 0.007536594}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-7307', u'factorValue': u'amygdala', u'expression': u'UP', u'pvalue': 2.641141e-13}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-7307', u'factorValue': u'ventral tegmental area', u'expression': u'UP', u'pvalue': 4.6068708e-11}, {u'
technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-7307', u'factorValue': u'adrenal gland cortex', u'expression': u'UP', u'pvalue': 6.024702e-10}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-7307', u'factorValue': u'trachea', u'expression': u'DOWN', u'pvalue': 0.008862185}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-7307', u'factorValue': u'vulva', u'expression': u'DOWN', u'pvalue': 1.9562876e-05}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-7307', u'factorValue': u'substantia nigra pars compacta', u'expression': u'UP', u'pvalue': 8.931348e-11}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-7307', u'factorValue': u'tongue', u'expression': u'DOWN', u'pvalue': 0.0012368818}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-7307', u'factorValue': u'skin', u'expression': u'UP', u'pvalue': 0.006813136}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-7307', u'factorValue': u'temporal lobe', u'expression': u'UP', u'pvalue': 2.0233852e-06}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-7307', u'factorValue': u'tonsil', u'expression': u'DOWN', u'pvalue': 7.0418486e-05}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-7307', u'factorValue': u'brain', u'expression': u'UP', u'pvalue': 0.0011998765}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-7307', u'factorValue': u'prostate', u'expression': u'DOWN', u'pvalue': 4.8354277e-06}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-7307', u'factorValue': u'ovary', u'expression': u'DOWN', u'pvalue': 0.010235655}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-7307', u'factorValue': u'kidney', u'expression': u'DOWN', u'pvalue': 0.016107103}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-7307', u'factorValue': u'lymph node', u'expression': u'UP', u'pvalue': 9.117638e-05}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-7307', u'factorValue': u'deltoid muscle', u'expression': u'DOWN', u'pvalue': 2.5611981e-16}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-7307', u'factorValue': u'substantia nigra', u'expression': u'UP', u'pvalue': 1.0689047e-10}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-7307', u'factorValue': u'frontal lobe', u'expression': u'UP', u'pvalue': 3.7341495e-06}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-7307', u'factorValue': u'heart ventricle', u'expression': u'DOWN', u'pvalue': 0.044484634}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-2665', u'factorValue': u'lymph node', u'expression': u'UP', u'pvalue': 0.00018994037}, {u'technologyPlatform': u'A-AFFY-
33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-2665', u'factorValue': u'tonsil', u'expression': u'DOWN', u'pvalue': 0.00018994037}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'groups_369', u'experimentId': u'E-MTAB-62', u'factorValue': u'epidermis', u'expression': u'DOWN', u'pvalue': 0.041385856}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'groups_369', u'experimentId': u'E-MTAB-62', u'factorValue': u'brain', u'expression': u'UP', u'pvalue': 0.0}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-MTAB-62', u'factorValue': u'placenta', u'expression': u'DOWN', u'pvalue': 0.0038298161}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-MTAB-62', u'factorValue': u'muscle', u'expression': u'UP', u'pvalue': 3.1947636e-08}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-MTAB-62', u'factorValue': u'lung', u'expression': u'DOWN', u'pvalue': 0.012748965}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'groups_96', u'experimentId': u'E-MTAB-62', u'factorValue': u'frontal cortex', u'expression': u'UP', u'pvalue': 2.893806e-29}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'blood_nonblood_meta_groups', u'experimentId': u'E-MTAB-62', u'factorValue': u'blood', u'expression': u'DOWN', u'pvalue': 0.0}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'groups_96', u'experimentId': u'E-MTAB-62', u'factorValue': u'lymph node', u'expression': u'UP', u'pvalue': 6.229111e-11}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-MTAB-62', u'factorValue': u'gingiva', u'expression': u'UP', u'pvalue': 0.015670406}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'groups_96', u'experimentId': u'E-MTAB-62', u'factorValue': u'cerebellum', u'expression': u'UP', u'pvalue': 0.0003318383}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-MTAB-62', u'factorValue': u'cord blood', u'expression': u'DOWN', u'pvalue': 8.6808584e-05}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-MTAB-62', u'factorValue': u'left ventricular myocardium', u'expression': u'DOWN', u'pvalue': 0.042837437}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-MTAB-62', u'factorValue': u'hypothalamus', u'expression': u'UP', u'pvalue': 2.11633e-40}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'groups_369', u'experimentId': u'E-MTAB-62', u'factorValue': u'amygdala', u'expression': u'UP', u'pvalue': 0.00092426006}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-MTAB-62', u'factorValue': u'bladder', u'expression': u'DOWN', u'pvalue': 3.5734706e-15}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'groups_369', u'experimentId': u'E-MTAB-62', u'factorValue': u'myometrium', u'expression': u'UP', u'pvalue': 5.5499697e-13}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-MTAB-62', u'factorValue': u'skeletal muscle', u'expression': u'DOWN', u'pvalue': 5.8480187e-12}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-MTAB-62', u'
factorValue': u'bronchial epithelium', u'expression': u'DOWN', u'pvalue': 0.00024004691}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'groups_369', u'experimentId': u'E-MTAB-62', u'factorValue': u'prefrontal cortex', u'expression': u'UP', u'pvalue': 0.0052393237}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-MTAB-62', u'factorValue': u'esophagus', u'expression': u'DOWN', u'pvalue': 0.00037176593}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-MTAB-62', u'factorValue': u'peroneal nerve', u'expression': u'UP', u'pvalue': 5.3110984e-05}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-MTAB-62', u'factorValue': u'small intestine', u'expression': u'DOWN', u'pvalue': 0.0024232026}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'groups_369', u'experimentId': u'E-MTAB-62', u'factorValue': u'hippocampus CA1', u'expression': u'UP', u'pvalue': 1.1742175e-09}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'groups_96', u'experimentId': u'E-MTAB-62', u'factorValue': u'hypothalamus', u'expression': u'UP', u'pvalue': 0.0}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-MTAB-62', u'factorValue': u'blood', u'expression': u'DOWN', u'pvalue': 0.0}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-MTAB-62', u'factorValue': u'connective tissue', u'expression': u'UP', u'pvalue': 2.7552618e-09}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'groups_96', u'experimentId': u'E-MTAB-62', u'factorValue': u'myometrium', u'expression': u'UP', u'pvalue': 4.467125e-11}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'groups_369', u'experimentId': u'E-MTAB-62', u'factorValue': u'hypothalamus', u'expression': u'UP', u'pvalue': 0.0}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-MTAB-62', u'factorValue': u'hippocampus CA1', u'expression': u'UP', u'pvalue': 1.1971126e-12}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'groups_96', u'experimentId': u'E-MTAB-62', u'factorValue': u'skeletal muscle', u'expression': u'DOWN', u'pvalue': 0.015543884}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-MTAB-62', u'factorValue': u'palatine tonsil', u'expression': u'DOWN', u'pvalue': 1.0271089e-07}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'groups_369', u'experimentId': u'E-MTAB-62', u'factorValue': u'blood', u'expression': u'DOWN', u'pvalue': 1.3642394e-25}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-MTAB-62', u'factorValue': u'skin', u'expression': u'UP', u'pvalue': 1.3417452e-06}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'groups_369', u'experimentId': u'E-MTAB-62', u'factorValue': u'skeletal muscle', u'expression': u'DOWN', u'pvalue': 0.005092379}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-MTAB-62', u'factorValue': u'conjunctiva', u'expression': u'DOWN', u'pvalue': 0.00034542984}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-MTAB-62', u'factorValue': u'prostate', u'expression': u'DOWN', u'pvalue': 2.7021399e-11}, {u'
technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'groups_96', u'experimentId': u'E-MTAB-62', u'factorValue': u'blood', u'expression': u'DOWN', u'pvalue': 4.404179e-19}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'groups_369', u'experimentId': u'E-MTAB-62', u'factorValue': u'hypopharynx', u'expression': u'DOWN', u'pvalue': 0.00029437526}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-MTAB-62', u'factorValue': u'colon mucosa', u'expression': u'DOWN', u'pvalue': 9.01669e-07}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-MTAB-62', u'factorValue': u'thymus', u'expression': u'DOWN', u'pvalue': 7.4298646e-17}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'groups_96', u'experimentId': u'E-MTAB-62', u'factorValue': u'brain', u'expression': u'UP', u'pvalue': 0.0}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-MTAB-62', u'factorValue': u'colon', u'expression': u'DOWN', u'pvalue': 2.857151e-26}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'groups_369', u'experimentId': u'E-MTAB-62', u'factorValue': u'small intestine', u'expression': u'DOWN', u'pvalue': 0.008781115}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-MTAB-62', u'factorValue': u'mammary gland', u'expression': u'DOWN', u'pvalue': 2.7153183e-08}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-MTAB-62', u'factorValue': u'quadriceps', u'expression': u'DOWN', u'pvalue': 0.0016316664}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-MTAB-62', u'factorValue': u'myometrium', u'expression': u'UP', u'pvalue': 0.00080523064}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-MTAB-62', u'factorValue': u'larynx', u'expression': u'DOWN', u'pvalue': 1.5346237e-06}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-MTAB-62', u'factorValue': u'uterus', u'expression': u'UP', u'pvalue': 1.5390018e-21}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-MTAB-62', u'factorValue': u'hypopharynx', u'expression': u'DOWN', u'pvalue': 7.44622e-06}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-MTAB-62', u'factorValue': u'tibia', u'expression': u'UP', u'pvalue': 0.0036186767}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'groups_369', u'experimentId': u'E-MTAB-62', u'factorValue': u'testis', u'expression': u'DOWN', u'pvalue': 0.04812776}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'groups_369', u'experimentId': u'E-MTAB-62', u'factorValue': u'cerebellum', u'expression': u'UP', u'pvalue': 0.000399511}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'groups_369', u'experimentId': u'E-MTAB-62', u'factorValue': u'caudate nucleus', u'expression': u'UP', u'pvalue': 9e-44}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'metagroups_6', u'experimentId': u'E-MTAB-62', u'factorValue': u'brain', u'expression': u'UP', u'pvalue': 0.0}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-MTAB-62', u'
factorValue': u'umbilical vein', u'expression': u'DOWN', u'pvalue': 0.013103377}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-MTAB-62', u'factorValue': u'cardiac ventricle', u'expression': u'DOWN', u'pvalue': 1.2038082e-05}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'groups_369', u'experimentId': u'E-MTAB-62', u'factorValue': u'frontal cortex', u'expression': u'UP', u'pvalue': 3.1047073e-35}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'groups_369', u'experimentId': u'E-MTAB-62', u'factorValue': u'lymph node', u'expression': u'UP', u'pvalue': 6.941743e-13}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-MTAB-62', u'factorValue': u'cerebellum', u'expression': u'DOWN', u'pvalue': 0.030826267}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'groups_4_blood', u'experimentId': u'E-MTAB-62', u'factorValue': u'blood', u'expression': u'DOWN', u'pvalue': 0.0}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-MTAB-62', u'factorValue': u'tongue', u'expression': u'DOWN', u'pvalue': 0.0022402948}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-MTAB-62', u'factorValue': u'brain', u'expression': u'UP', u'pvalue': 0.0}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-MTAB-62', u'factorValue': u'tonsil', u'expression': u'DOWN', u'pvalue': 0.007815564}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-MTAB-62', u'factorValue': u'kidney', u'expression': u'DOWN', u'pvalue': 3.8331652e-10}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'groups_96', u'experimentId': u'E-MTAB-62', u'factorValue': u'caudate nucleus', u'expression': u'UP', u'pvalue': 3.181819e-36}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-MTAB-62', u'factorValue': u'lymph node', u'expression': u'UP', u'pvalue': 0.00048711654}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-MTAB-62', u'factorValue': u'cervix', u'expression': u'DOWN', u'pvalue': 1.9412683e-17}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'metagroups_6', u'experimentId': u'E-MTAB-62', u'factorValue': u'muscle', u'expression': u'DOWN', u'pvalue': 7.835599e-14}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-MTAB-62', u'factorValue': u'liver', u'expression': u'DOWN', u'pvalue': 7.811436e-10}, {u'technologyPlatform': u'A-ENST-3', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-24283', u'factorValue': u'prostate', u'expression': u'DOWN', u'pvalue': 1.9796937e-26}, {u'technologyPlatform': u'A-ENST-3', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-24283', u'factorValue': u'brain', u'expression': u'UP', u'pvalue': 1.7826682e-16}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-AFMX-5', u'factorValue': u'adrenal gland', u'expression': u'UP', u'pvalue': 4.7325666e-05}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-AFMX-5', u'factorValue': u'cingulate cortex', u'expression': u'UP', u'pvalue': 0.026130043}, {u'technologyPlatform': u'A-AFFY-33'
, u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-AFMX-5', u'factorValue': u'testis', u'expression': u'DOWN', u'pvalue': 0.006425173}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-AFMX-5', u'factorValue': u'hypothalamus', u'expression': u'UP', u'pvalue': 0.0053338334}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-AFMX-5', u'factorValue': u'whole brain', u'expression': u'UP', u'pvalue': 1.4180914e-06}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-AFMX-5', u'factorValue': u'adrenal cortex', u'expression': u'UP', u'pvalue': 0.005046457}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-AFMX-5', u'factorValue': u'amygdala', u'expression': u'UP', u'pvalue': 2.3208318e-06}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-AFMX-5', u'factorValue': u'brain', u'expression': u'UP', u'pvalue': 0.0007740216}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-3526', u'factorValue': u'trigeminal ganglion', u'expression': u'UP', u'pvalue': 1.5278668e-12}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-3526', u'factorValue': u'thyroid gland', u'expression': u'DOWN', u'pvalue': 0.00058411027}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-3526', u'factorValue': u'lung', u'expression': u'DOWN', u'pvalue': 0.022793416}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-3526', u'factorValue': u'parietal lobe', u'expression': u'UP', u'pvalue': 1.4526976e-11}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-3526', u'factorValue': u'corpus callosum', u'expression': u'UP', u'pvalue': 4.855762e-09}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-3526', u'factorValue': u'subthalamic nucleus', u'expression': u'UP', u'pvalue': 3.4395705e-17}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-3526', u'factorValue': u'midbrain', u'expression': u'UP', u'pvalue': 3.4437169e-09}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-3526', u'factorValue': u'salivary gland', u'expression': u'DOWN', u'pvalue': 4.9288915e-06}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-3526', u'factorValue': u'amygdala', u'expression': u'UP', u'pvalue': 1.5527924e-23}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-3526', u'factorValue': u'dorsal root ganglion', u'expression': u'UP', u'pvalue': 1.9259039e-10}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-3526', u'factorValue': u'ventral tegmental area', u'expression': u'UP', u'pvalue': 2.114078e-20}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-3526', u'factorValue': u'pituitary gland', u'expression': u'DOWN', u'pvalue': 3.583607e-11}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'
ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-3526', u'factorValue': u'adrenal gland cortex', u'expression': u'UP', u'pvalue': 3.419894e-19}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-3526', u'factorValue': u'trachea', u'expression': u'DOWN', u'pvalue': 8.608623e-05}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-3526', u'factorValue': u'vulva', u'expression': u'DOWN', u'pvalue': 1.4239574e-12}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-3526', u'factorValue': u'spleen', u'expression': u'UP', u'pvalue': 0.00027847732}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-3526', u'factorValue': u'hypothalamus', u'expression': u'UP', u'pvalue': 7.368337e-27}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-3526', u'factorValue': u'bronchus', u'expression': u'DOWN', u'pvalue': 6.2420535e-05}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-3526', u'factorValue': u'medulla', u'expression': u'UP', u'pvalue': 1.31106134e-23}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-3526', u'factorValue': u'myometrium', u'expression': u'DOWN', u'pvalue': 0.030321287}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-3526', u'factorValue': u'temporal lobe', u'expression': u'UP', u'pvalue': 2.9953304e-11}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-3526', u'factorValue': u'thalamus', u'expression': u'UP', u'pvalue': 3.3418779e-15}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-3526', u'factorValue': u'tonsil', u'expression': u'DOWN', u'pvalue': 1.9964386e-12}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-3526', u'factorValue': u'skeletal muscle', u'expression': u'DOWN', u'pvalue': 3.7091205e-20}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-3526', u'factorValue': u'ovary', u'expression': u'DOWN', u'pvalue': 5.0478156e-11}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-3526', u'factorValue': u'adipose tissue', u'expression': u'DOWN', u'pvalue': 0.049409356}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-3526', u'factorValue': u'vagina', u'expression': u'DOWN', u'pvalue': 0.0034223283}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-3526', u'factorValue': u'lymph node', u'expression': u'UP', u'pvalue': 9.105629e-09}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-3526', u'factorValue': u'cerebral cortex', u'expression': u'UP', u'pvalue': 7.926423e-12}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-3526', u'factorValue': u'bone marrow', u'expression': u'DOWN', u'pvalue': 7.3046627e-22}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'
experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-3526', u'factorValue': u'occipital lobe', u'expression': u'UP', u'pvalue': 1.1738397e-08}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-3526', u'factorValue': u'spinal cord', u'expression': u'UP', u'pvalue': 2.434041e-31}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-3526', u'factorValue': u'substantia nigra', u'expression': u'UP', u'pvalue': 9.4929104e-23}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-3526', u'factorValue': u'esophagus', u'expression': u'DOWN', u'pvalue': 0.00020646081}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-3526', u'factorValue': u'frontal lobe', u'expression': u'UP', u'pvalue': 5.0762332e-11}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-3526', u'factorValue': u'hippocampus', u'expression': u'UP', u'pvalue': 3.0278377e-12}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-3526', u'factorValue': u'heart ventricle', u'expression': u'DOWN', u'pvalue': 0.00019986532}, {u'technologyPlatform': u'A-AFFY-1', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-803', u'factorValue': u'spleen', u'expression': u'UP', u'pvalue': 0.04559776}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-13911', u'factorValue': u'stomach', u'expression': u'DOWN', u'pvalue': 0.02985127}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-20081', u'factorValue': u'cervix', u'expression': u'UP', u'pvalue': 1.2328218e-07}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-20081', u'factorValue': u'mammary gland', u'expression': u'DOWN', u'pvalue': 1.2328218e-07}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'cell_type', u'experimentId': u'E-MEXP-2488', u'factorValue': u'articular cartilage', u'expression': u'UP', u'pvalue': 0.015366495}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'material_type', u'experimentId': u'E-GEOD-9171', u'factorValue': u'organism_part', u'expression': u'UP', u'pvalue': 9.653334e-06}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'material_type', u'experimentId': u'E-GEOD-9171', u'factorValue': u'organism_part', u'expression': u'UP', u'pvalue': 9.653334e-06}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-9196', u'factorValue': u'prostate', u'expression': u'DOWN', u'pvalue': 2.0058445e-05}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-9196', u'factorValue': u'peripheral blood', u'expression': u'DOWN', u'pvalue': 7.583237e-07}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-9531', u'factorValue': u'testis', u'expression': u'DOWN', u'pvalue': 0.02204359}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-9531', u'factorValue': u'cerebral cortex', u'expression': u'UP', u'pvalue': 1.3771034e-05}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor':
 u'organism_part', u'experimentId': u'E-GEOD-9531', u'factorValue': u'thymus', u'expression': u'DOWN', u'pvalue': 0.00030022074}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-MTAB-69', u'factorValue': u'cerebrospinal fluid', u'expression': u'UP', u'pvalue': 1.7363807e-06}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-2004', u'factorValue': u'spleen', u'expression': u'UP', u'pvalue': 0.004405689}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-2004', u'factorValue': u'kidney', u'expression': u'DOWN', u'pvalue': 0.00089061377}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-2240', u'factorValue': u'ventricular myocardium', u'expression': u'DOWN', u'pvalue': 0.00015838639}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-2240', u'factorValue': u'atrial myocardium', u'expression': u'UP', u'pvalue': 0.00015838639}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-8167', u'factorValue': u'small intestine', u'expression': u'DOWN', u'pvalue': 5.7003243e-05}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-8167', u'factorValue': u'stomach', u'expression': u'UP', u'pvalue': 5.7003243e-05}, {u'technologyPlatform': u'A-AFFY-1', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'cell_type', u'experimentId': u'E-GEOD-3026', u'factorValue': u'whole blood', u'expression': u'UP', u'pvalue': 1.5171886e-13}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-TABM-145', u'factorValue': u'adrenal gland', u'expression': u'UP', u'pvalue': 8.322293e-05}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-TABM-145', u'factorValue': u'cingulate cortex', u'expression': u'UP', u'pvalue': 0.032085206}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-TABM-145', u'factorValue': u'testis', u'expression': u'DOWN', u'pvalue': 0.015120312}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-TABM-145', u'factorValue': u'hypothalamus', u'expression': u'UP', u'pvalue': 0.007204588}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-TABM-145', u'factorValue': u'whole brain', u'expression': u'UP', u'pvalue': 2.9735847e-06}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-TABM-145', u'factorValue': u'adrenal cortex', u'expression': u'UP', u'pvalue': 0.0068354467}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-TABM-145', u'factorValue': u'amygdala', u'expression': u'UP', u'pvalue': 4.754347e-06}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-TABM-145', u'factorValue': u'brain', u'expression': u'UP', u'pvalue': 0.0011688238}, {u'technologyPlatform': u'A-ENST-3', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-MTAB-513', u'factorValue': u'brain', u'expression': u'UP', u'pvalue': 0.0006164182}, {u'technologyPlatform': u'A-ENST-3', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-MTAB-
513', u'factorValue': u'prostate', u'expression': u'UP', u'pvalue': 0.01729891}, {u'technologyPlatform': u'A-ENST-3', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-MTAB-513', u'factorValue': u'skeletal muscle', u'expression': u'DOWN', u'pvalue': 1.1980677e-07}, {u'technologyPlatform': u'A-ENST-3', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-MTAB-513', u'factorValue': u'ovary', u'expression': u'UP', u'pvalue': 0.037471082}, {u'technologyPlatform': u'A-ENST-3', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-MTAB-513', u'factorValue': u'adipose', u'expression': u'UP', u'pvalue': 0.0013151687}, {u'technologyPlatform': u'A-ENST-3', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-MTAB-513', u'factorValue': u'liver', u'expression': u'DOWN', u'pvalue': 0.027120614}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-MTAB-24', u'factorValue': u'testis', u'expression': u'DOWN', u'pvalue': 0.035364613}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-MTAB-24', u'factorValue': u'hypothalamus', u'expression': u'UP', u'pvalue': 0.01676802}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-MTAB-24', u'factorValue': u'adrenal gland', u'expression': u'UP', u'pvalue': 0.0011531377}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-MTAB-24', u'factorValue': u'blood', u'expression': u'DOWN', u'pvalue': 0.004815153}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-MTAB-24', u'factorValue': u'salivary gland', u'expression': u'DOWN', u'pvalue': 0.02053008}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-MTAB-24', u'factorValue': u'amygdala', u'expression': u'UP', u'pvalue': 0.0001963649}, {u'technologyPlatform': u'A-AFFY-1', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-1402', u'factorValue': u'peripheral blood', u'expression': u'DOWN', u'pvalue': 1.13358794e-07}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-AFMX-6', u'factorValue': u'caudate nucleus', u'expression': u'UP', u'pvalue': 3.2838877e-06}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-AFMX-6', u'factorValue': u'cerebellum', u'expression': u'DOWN', u'pvalue': 6.023949e-22}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-MEXP-433', u'factorValue': u'blood', u'expression': u'DOWN', u'pvalue': 0.046527352}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-MTAB-25', u'factorValue': u'adrenal gland', u'expression': u'UP', u'pvalue': 2.0328798e-05}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-MTAB-25', u'factorValue': u'blood', u'expression': u'DOWN', u'pvalue': 7.5516073e-06}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-MTAB-25', u'factorValue': u'salivary gland', u'expression': u'DOWN', u'pvalue': 0.026166877}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-MTAB-25', u'factorValue': u'amygdala', u'expression': u'UP', u'pvalue': 1.6430526e-07}, {u'
technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-MTAB-25', u'factorValue': u'testis', u'expression': u'DOWN', u'pvalue': 0.0018278456}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-MTAB-25', u'factorValue': u'hypothalamus', u'expression': u'UP', u'pvalue': 0.0021846734}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-MTAB-25', u'factorValue': u'brain', u'expression': u'UP', u'pvalue': 0.00017227749}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-MTAB-25', u'factorValue': u'olfactory bulb', u'expression': u'UP', u'pvalue': 0.044298626}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-MTAB-25', u'factorValue': u'bone marrow', u'expression': u'DOWN', u'pvalue': 0.04899348}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-MTAB-25', u'factorValue': u'spinal cord', u'expression': u'UP', u'pvalue': 0.03662241}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-13319', u'factorValue': u'myometrium', u'expression': u'DOWN', u'pvalue': 0.0010488235}, {u'technologyPlatform': u'A-AFFY-44', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-TABM-130', u'factorValue': u'testis', u'expression': u'DOWN', u'pvalue': 0.021123799}, {u'technologyPlatform': u'A-AFFY-33', u'geneName': u'ENSG00000162512', u'experimentalFactor': u'organism_part', u'experimentId': u'E-GEOD-3982', u'factorValue': u'cord blood', u'expression': u'UP', u'pvalue': 0.02564167}], u'transcripts': [{u'status': u'KNOWN', u'xrefs': [{u'dbDisplayName': u'Ensembl gene', u'id': u'ENSG00000162512', u'dbName': u'ensembl_gene'}, {u'dbDisplayName': u'Vega gene', u'id': u'SDC3', u'dbName': u'vega_gene'}, {u'dbDisplayName': u'Ensembl transcript', u'id': u'ENST00000336798', u'dbName': u'ensembl_transcript'}, {u'dbDisplayName': u'Ensembl protein', u'id': u'ENSP00000338346', u'dbName': u'ensembl_protein'}, {u'dbDisplayName': u'InterPro', u'id': u'IPR003585', u'dbName': u'interpro'}, {u'dbDisplayName': u'InterPro', u'id': u'IPR027789', u'dbName': u'interpro'}, {u'dbDisplayName': u'Vega transcript', u'id': u'OTTHUMT00000102016', u'dbName': u'vega_transcript'}, {u'dbDisplayName': u'Vega transcript', u'id': u'SDC3-001', u'dbName': u'vega_transcript'}, {u'dbDisplayName': u'UniProtKB/TrEMBL', u'id': u'D3DPN2', u'dbName': u'uniprotkb/trembl'}, {u'dbDisplayName': u'UCSC Stable ID', u'id': u'uc001bsd.2', u'dbName': u'ucsc_stable_id'}, {u'dbDisplayName': u'UCSC Stable ID', u'id': u'uc001bsd', u'dbName': u'ucsc_stable_id'}, {u'dbDisplayName': u'Human Protein Atlas', u'id': u'CAB025786', u'dbName': u'human_protein_atlas'}, {u'dbDisplayName': u'Human Protein Atlas', u'id': u'HPA017087', u'dbName': u'human_protein_atlas'}, {u'dbDisplayName': u'European Nucleotide Archive', u'id': u'AL445235', u'dbName': u'european_nucleotide_archive'}, {u'dbDisplayName': u'European Nucleotide Archive', u'id': u'CH471059', u'dbName': u'european_nucleotide_archive'}, {u'dbDisplayName': u'GO', u'id': u'GO:0016021', u'dbName': u'go'}, {u'dbDisplayName': u'HGNC transcript name', u'id': u'SDC3-001', u'dbName': u'hgnc_transcript_name'}, {u'dbDisplayName': u'Vega translation', u'id': u'139894', u'dbName': u'vega_translation'}, {u'dbDisplayName': u'Vega translation', u'id': u'OTTHUMP00000040576', u'dbName': u'vega_translation'}, {u'dbDisplayName': u'GOSlim GOA', u'id': u'GO:0005575', u'dbName': u'goslim_goa'}, {u'dbDisplayName': u'INSDC protein ID', u'id': u'EAX07636.1', u'dbName': u'insdc_protein_id'}, {u'dbDisplayName': u'INSDC protein ID', u'id': u'EAX07636', u'dbName': u'insdc_protein_id'
}, {u'dbDisplayName': u'INSDC protein ID', u'id': u'EAX07638.1', u'dbName': u'insdc_protein_id'}, {u'dbDisplayName': u'INSDC protein ID', u'id': u'EAX07638', u'dbName': u'insdc_protein_id'}, {u'dbDisplayName': u'Havana translation', u'id': u'OTTHUMP00000040576', u'dbName': u'havana_translation'}, {u'dbDisplayName': u'Havana transcript', u'id': u'OTTHUMT00000102016', u'dbName': u'havana_transcript'}, {u'dbDisplayName': u'UniParc', u'id': u'UPI000013571A', u'dbName': u'uniparc'}, {u'dbDisplayName': u'PrimeView', u'id': u'11739277_at', u'dbName': u'primeview'}, {u'dbDisplayName': u'U133_X3P', u'id': u'g7662137_3p_at', u'dbName': u'u133_x3p'}, {u'dbDisplayName': u'U133_X3P', u'id': u'Hs2.158287.2.S1_3p_s_at', u'dbName': u'u133_x3p'}, {u'dbDisplayName': u'HG-U133A_2', u'id': u'202898_at', u'dbName': u'hg_u133a_2'}, {u'dbDisplayName': u'HG-U133A', u'id': u'202898_at', u'dbName': u'hg_u133a'}, {u'dbDisplayName': u'HG-U133_Plus_2', u'id': u'202898_at', u'dbName': u'hg_u133_plus_2'}, {u'dbDisplayName': u'PrimeView', u'id': u'11739276_at', u'dbName': u'primeview'}, {u'dbDisplayName': u'HG-U95Av2', u'id': u'32092_at', u'dbName': u'hg_u95av2'}, {u'dbDisplayName': u'HG-U95A', u'id': u'32092_at', u'dbName': u'hg_u95a'}, {u'dbDisplayName': u'HG-U133_Plus_2', u'id': u'1554864_a_at', u'dbName': u'hg_u133_plus_2'}, {u'dbDisplayName': u'UniProtKB ACC', u'id': u'D3DPN2', u'dbName': u'uniprotkb_acc'}, {u'dbDisplayName': u'UniProtKB ID', u'id': u'D3DPN2_HUMAN', u'dbName': u'uniprotkb_id'}], u'end': 31351587, u'name': u'SDC3-001', u'exons': [{u'exonNumber': 1, u'end': 31351587, u'genomicCodingEnd': 31350094, u'sequence': u'CTGAGCCACCTCTGTGGGTCCAGGGGCAGTGGTCCCCAGGGGCAGGGTGCTCCTCTCAGGGATGTCAGGCTCCTGGGTGGTGGCCGGCCTGGGAAGGGCTCTTGGCCGGGAGGTAGCTGTGCTGACCAGCCTGGGTGTTGGGGCCTCGGTGTCCAAGACAGCCGCCGTGGTGGGCGGGGAGGGCGCCTCGGGGGTAGTGGCCCGTGCCGTAGCCACTGTGGTCAGTGGGAGAGGCAGAAGCCTCCGTACGCCAGTGGTCCTTATAACAGCAGTGGTGGCCGTAAAAGGGGGTGCTGCAGGGGTGCTGGGGGTGGCGGTGGCCACTGTGGCAGGCACTGTGGCCACAGTCGGGTCCCCTGTGCTTGTGGCAGCAGTGGTAGCCATGGTAGTGGAGACGGTGGTGGCTCTCTGGCTGGGCTCTTCCGGGACTTCTGTCACCACCAGGGGGCTGGTGGCTGGCTCCAGGGTGGGGCGCTCAGAGGGGAGCTCTTCAAATGGTGTGCCCACAGGCTGGATGTTCGTGGTGGGCAGCACCGCAGGTGTGGTGGACACCGCCAGGGCTACATCTGGGCTGAAGCGCATGGCTGTCTCAATGCCCGACTCCTGCTCGAAGTCTGAGGGGGTGGGGGAGAGGGAGAGAGCTAGGGAGCTGGGTGGTTGTGAGGGGCATGAGGATCCCAGGTAAGCAATGGCCATCAAGATTAGGTCTCCCAACCCCCTCTCTTTACCCAATTTTCCCAGAAAAGATGAGAGAAAGGAGGAAGGCACAGCCCAGCTAAAGGTGGTCAGTTGCTGATGTTCCCCAACTTCTCTCTGCCAAGTCAAAAATTCTGGGGGCCGCCTCTCCCGGGAAGCCTTCCTTGACTATTCCTGCCCACCCAGCCTACAGTTTCTATGAGGTTGAATCCAGGCAGCAGCAACTGAGGCGCTACTGGCTGCAAAACTTGCTGGGGCTTGCAGGGGAACACAGGAGTGGCATTCTGGGAAGAGTCAGACCCCAAAGGCACCCCTACCACAAGCTCAAGGCAGGGGTGGTACACTAAGGGCTTCCCCCAGAGGCAGAGGCGGAGGGTAAAAGGGAAAAGAAGCCCTTGAGGCAGGGGAACTGCTTGAGCAATCTGGCTGACGCAAAGCCGGGACAGTGAAGGAACTTGGGAGGAAATGAGATGGGGAGTAGGGGATGGGGGAGGGAGAAGCCACAGCCAGCTCCTGGGCTCGGAACCAGGCAGGAGGGAGGGGAGCCAGGGAACTTTGCGAATAGAGATGTGACCCAATATAAACGGGTTTTACAAAGATTAATTTGAAAGAGGCTCAAAGGACTTGGCTAAGGAGGGGAGACCAGAGGCGAGGGCTGTGGGGAGCCAGCTCTGTGGCGTGCAGACCCCGTACCATCTCCTCAGATGCCAGCCCGTGCCCTCACTGGGCCCAGTCTCAGCTGCCTTCTTTTTGCTACCATTTTGAGAGCTCCTCCTCTGTGCCAGACCCCAGCTTCCTATCCCAAACCCTCCTAGAGGCACTGAGAAGAAGTCGTATTTCTCACCATCCACAGGTGAAAATACAGGGATTCAGGGAGGGGGAGCACCGAGGGGCACACAGTTGCTACATGGCAGAGTGGGGTTCGCGGTGCCCTTCTCTCCCGAGATTCTGCTAGACCCAGCTGACCTGGCTCCCCTTCCCCAGGGCGGGGCCATCCCAGGCACCACTTGAAGCACCTGCCCTGTGTCATCACTGCCCTAACCCCACCATTGGCCACAGCTTATTGCACCTGACGGGACCACCGGAACCAAGCAAGGTCTGCAGAGAAAGCCACATAGCACACACAAAGATGCAGACGTGGGACCCTGGAGACCTGGACATTCTGGGCCCTGAGGTCCTCCCAGGTCTTGTTCTATCCCCAGAAGGATGTTCTGCCCTTCTTGTTCTGGGGATCCAGAGCAAGAAGAACTTGCCTGACCCAGGCAGTGAATGCCCCCTGCCTCACTGAAGCAAGCCCCCCGTGGGCTTCTCAGAGTTGAGGCTGGATACAGACTGGTCACTGCCCCCAGGCAGAGGTAGGGAGGGGGGTACTTACAGCCCGAGCCCGACCCCGAGTAGAGGTCATCCAGTTCATCATCGGGAAAGGAGTCATCATCCCCAGAGCCCTCCAGGTCCACGGGTCTCTCGAAGTTCTCACTGCGCCAGCGCTGGGC', u'cdsEnd': 696, u'cdnaCodingEnd': 2189, u'start': 31349399, u'phase': 0, u'strand': u'-', u'genomicCodingStart': 31349399, u'cdnaCodingStart': 1494, u'cdsStart': 1, u'id': u'ENSE00001909382', u'chromosome': u'1'}, {u'exonNumber': 2, u'end': 31347435, u'genomicCodingEnd': 
31347435, u'sequence': u'CTACGAGCACCTCCTTCCGCTCCAGGATACTCTTCTGAGGCAGCTGAGCAGCTGAGCTGCCCGAGTCGATGGCATTGTCCAGGAGGCCAGGGCCCGGGCGGGCACCCTTGGGCAGTGTCCCAGGTGGAGATGATGCCTTGGCCGCAGCCCCTCCCACAGCTACCACCTCATTGGCTGTGTCTGGTTGTGTGGTCTCTTCTTCTGGCAGCTCGAAGTCTCCACTGGGCCCCCCACTCACCGGAACCTCTGGCTCATCCCGGATTGTGGTCAGGAAGGTCTCTGGAGTTGGGGT', u'cdsEnd': 988, u'cdnaCodingEnd': 2481, u'start': 31347144, u'phase': 0, u'strand': u'-', u'genomicCodingStart': 31347144, u'cdnaCodingStart': 2190, u'cdsStart': 697, u'id': u'ENSE00001065952', u'chromosome': u'1'}, {u'exonNumber': 3, u'end': 31346224, u'genomicCodingEnd': 31346224, u'sequence': u'CATTTCAGCTTAATTTTATTTCCTCTTATAAATGGGCACAGCACAGGAAGTGTTAAAAAAACAAACAAACAAAAAAAAAAAAAAAAAAAAAAAAACAAAAACAAAACCAGTTCCTTCACAAGGCTGGAACAGGAGAGTACCCGCAGTGGGGCAGGCGCCTTGGTCTCTTTTTTCCACTGTCTTTTTCTTTTGTTTTTCTTATTTAAGGTTTTGGCCATGAACTCAGGACAGGTATGGTTAATAAACAGGTTACAGGGGAGAGAAGGGGCAGGGAAGGCCTGGGGGAGGGAATGGCAGACCCCCACCCACCCCAGGCAGGTTCTGTACAGGAGAAAGGACTCACAGGAGGGAGGGACACTGTCTTCAGGGGGCTCTCTGGAGCCACGCTGCCTACGAAAAATATTTACATGCATTTGCCACGCTGAGGCCAGGGTCACTGTGGTGCCAGGCAGGCACCTGGGGGATGCTGGGGCCATCGGCTCTCAGATGGCAACTCCCAGGGCCCAGTCTCGATGCCTCTGTAAATCTGTACAGTTTGCGGGCTTCTATTTACAGGCAAGAGGCCTGGGGAGGCAAGTCCAGGGTTGTAGTTGTTGGGAGAAGAAATCCAGAGAACACAGGAGGCAGCCACTCCTACCCCATGAGGCAGAGGGTCTGCTCCCTGTGTCCAGGGGCCCCCACCAGGAGGCCTGACAGGCGGCTTTGCCAACCCCAGGGGGGTTTGGCCCACACACCCTAAGCCCTGCCCAGCCCTGGTTGCCACCCACATGCCTCCAGCGATCAAGGGGACCAGTCTTTCAGGCAAGGCCCCCATCTGGCCTCCTGGCCTCCTGGAGACAGGGTCTGGGCTCTCCAGGTCCTGGCCTGCCTCGTGCTCTGGCAGCCAAGGCCCCAGAGGCTCTCAAGCCACAGAAGCTCCCTCTCATTTGGAACTCCCTGTGCTTCCAGCAAATGCCAAAGCCCCTCAGAACACTCCATCACAGGCAGGGGTAGGGGGACATGAGGGCCCTGCACCCACATTGCACCTGGGAGAGCCTAGCTGGTCCTCACTGAACTCTCTTGGACTGCCTTGCCCCGGTCAGGCCGGCCAGGGCAGATTTGGGCTGGTCAGACTCCTCATCCTCAGGAGGATAAAGCCTGGACATCTGCCTTGGGTCCAGGGATCCATGAACAAGGCCCCTGGCCTCTTCTCTCAAATGCTAAGGACACAGAGAAGAGAAGCCAGTGCCTGGAGCCCAAGCCCCAAATCAGAAGCCAACCCCTGGGATGTGAGGAGCCAGGCCTGCCGGGGCCACCCCCACCATTGGCTCCAGCCCTACTGAGAAACTGCACCCACTGTTGGGTCTCCCACCTGGGGTCCAGCATCTTCTGGGGCTGGGGGCCCAAGCCCTTTTCTCCTCTATCCTCCCTGGTTTCTCAGCCTCGGCCTGCCCAGGCCGTCTCACCAGAGCTGTGCTCTCCAAGACAGCAGCACCCCAGGGAGCAGGGTAGGGAGGCTGAGCCTTGTGGTCTGTGGCCCCAGGACCCAGCCCTTCTGCTCCAAAGATGACTGAGGCCAACCCGCCCCCTCCAGATATCAGGGGCCCCCCATGCCCACTCTTCTAAGGCTGGGTCCACCTGGCTTCCTCACAAGCCTCTGGGCCCTGTGAAGGAGGGTTTTGGGACTGGAAGATGGAGCCCAGCCTGGAAAAGACAGGCTGTGGGACAGCCCCTGGAACCTCCCCCTCACTGCCTACACACCGCTACCCCTCATCCTGCAGAAATCTGCTGCCAGGGCATCTTGAAAAGGGCCCTGAAATAAAACCTGCCTTCCTGACTTGAATCTGGGATGTGGGTGAGGGGTGGGGGTGTGAGTGCCAGCCAATCGCAACTCACACCACATCCCTTTGGCTCCAAGAGGCCCCCTGCCAAGCACACCCTCCCCAAAAGATCTGTGACCCCACATTTAAAATACCGATGGAAATAGCCCTACTTGCTAGGTAACAAAGGAAGTAACCCCTCCCCCACTATCACCTGGTCTCATCCCTCAAACCCTGACCTCGGGGCCTGAGGGATCTGCAGGGGCTGCTTCCAGCCATGGCCCCTGAAGCTGCAGCCAGAATTGTTTGGCCAAATAGGTGAGGGGGTGTCCACAGGGAGGGCCTCTGGGCAGGTGGGCTGAGGTTGGCCTGCCAGGCAGAGGGCAGAGGGTGCGGAGGGCCCGCCCTCACAGGCACTTTGGAGACTTGTGTCCTGGGAGGCAGAGTCAGCCCCCTAGCTCAAAGCAGGAAGGGGACACAGGGAGATAAAGGAGCCCAACCACATGCCCCCTCCCTGCCCTGGGCCTTCCGTCCTGGGAGACCCAAGACCCCCCAACAACCTGGGGCCAAATTTCCTTCCTCAGCCTTAGAGGAGCCCCCAGGCTCCCAGCTAGTGGGGGTCTGGCCCCAAACCTCCCCCTCTGCCAGCTGCGGTGGGGAGGAAGCAGGTAGGGGTGAAGCCAGGCCCACCTGCATGCAATGCCCTAAAAGGGCTGTGGCCCCACACTTTTTCCGAGAAAGGCAAGGGCCTGCCTGTTTCCCTCCAGCATTGAGAGCAGGTCATGTGGAGTGAGACTGTGCATCCACATGGGATTGTGTCTGACACTGGCTGGGGTTGGCGGCTGCATGGTTGGTGTGGGCACCATGGCATGGGACTGAGTATGACGGGGCAACTTAGGGGGACCCAATATGGGCTGATTGTTCTGGCTCGATTCCACCCTCCCCAGTAAGCCTGAAAGCTGGAGACAATGTGTGTGGTGCCAGAGTGTGGGTGTATTTGGGGTAGGAGGAGGCCACACTGTCACTGTCATGTGACCATGACTAGTGACTTGCATTGCAGTACGTGTCTGGGGGTGTGTAAGTGATGCATGAGGATAAACATTCTTGGAAGGACGCGTGTGTTCTGTGATATGTCTTGATTGGCTGGGCGGTCAGGATTGCGTATGGTTTTGTCATTGCATGCTTTTGTCTTGTGTGTGACTGAGTGAAAATATGGTGATAGTGTGGGCAATGGTGTCTGTGCAGAGTCCCCTCATAGGAGGGACATCAGAGCAGCCCCTCCTCACCAGTGGCTGCCCCAGCACCCTCAGGAAGCTGTTTCTTGGGGGAAGATGCAGAAAGAAATGAAGTCTGGGTACATGTGTACTTGGCAGGCAAGAGGAGAGATTCAACAACCCCAGAGAGACCAGGACAAAACAGGCTGGTGACAAGGGACACCCTCTCACCCAGCTAGAGAGAGGCCCTGGGATACGAGCAAGAGGTTGCAGTGTCTAGATGATTTCAAGGGCTGTGTTTACCAAATGTTTGTCCTGGAAACCAGCCTGAGTGCCTCTCTGCCCCAAAAAGGAGATCTCAGTGAGCACTGTGGGTGCCAAGTCAGGGCTCAGGCTCATCTCAAGCCCCACCCTTTCTTCCACCACCAGCCAATCAGGAGCTTTCTTCCTCCCATCCATCTGAC
ATGAGGTCCTGAAGCCCCAGACTGGTGGCAGGGATGAGGGGAACAAGAGATGAGCTCGTAAGGGCACAGTCTGGGGCAGATGGCAGCAGCCCCTCTTCCTCGGGGAAGATCTGTGTGAGGCTGGCAGCCTGGGCAGACCTTGGGAGAGAGGGCAGAGAAGAACTGGGGCCAGGTTCCAGGCCCAGTCCCAGGCTTGGGCTGGTGGGGCCAGGCTGGGGACTGGACAGCAGGGTGGTGTTGAGGCTGCAGGGAGGCACTGTGGCTCCACTAGGCATAGAACTCCTCCTGCTTGTCAGGCTTCTGGTATGTGACGCTCGCCTGCTTGGGTTCCTCCAGCGTGTAGCTGCCCTCATCCTTTTTCTTCATACGATAGATGAGCAGTGTGACCAAGAAGGCAGCAAAGAGGGCGCCCACCACCCCGCCCACAATCACAG', u'cdsEnd': 1155, u'cdnaCodingEnd': 2648, u'start': 31342314, u'phase': 2, u'strand': u'-', u'genomicCodingStart': 31346058, u'cdnaCodingStart': 2482, u'cdsStart': 989, u'id': u'ENSE00001857328', u'chromosome': u'1'}], u'genomicCodingEnd': 31350094, u'cDnaSequence': u'GCCCAGCGCTGGCGCAGTGAGAACTTCGAGAGACCCGTGGACCTGGAGGGCTCTGGGGATGATGACTCCTTTCCCGATGATGAACTGGATGACCTCTACTCGGGGTCGGGCTCGGGCTGTAAGTACCCCCCTCCCTACCTCTGCCTGGGGGCAGTGACCAGTCTGTATCCAGCCTCAACTCTGAGAAGCCCACGGGGGGCTTGCTTCAGTGAGGCAGGGGGCATTCACTGCCTGGGTCAGGCAAGTTCTTCTTGCTCTGGATCCCCAGAACAAGAAGGGCAGAACATCCTTCTGGGGATAGAACAAGACCTGGGAGGACCTCAGGGCCCAGAATGTCCAGGTCTCCAGGGTCCCACGTCTGCATCTTTGTGTGTGCTATGTGGCTTTCTCTGCAGACCTTGCTTGGTTCCGGTGGTCCCGTCAGGTGCAATAAGCTGTGGCCAATGGTGGGGTTAGGGCAGTGATGACACAGGGCAGGTGCTTCAAGTGGTGCCTGGGATGGCCCCGCCCTGGGGAAGGGGAGCCAGGTCAGCTGGGTCTAGCAGAATCTCGGGAGAGAAGGGCACCGCGAACCCCACTCTGCCATGTAGCAACTGTGTGCCCCTCGGTGCTCCCCCTCCCTGAATCCCTGTATTTTCACCTGTGGATGGTGAGAAATACGACTTCTTCTCAGTGCCTCTAGGAGGGTTTGGGATAGGAAGCTGGGGTCTGGCACAGAGGAGGAGCTCTCAAAATGGTAGCAAAAAGAAGGCAGCTGAGACTGGGCCCAGTGAGGGCACGGGCTGGCATCTGAGGAGATGGTACGGGGTCTGCACGCCACAGAGCTGGCTCCCCACAGCCCTCGCCTCTGGTCTCCCCTCCTTAGCCAAGTCCTTTGAGCCTCTTTCAAATTAATCTTTGTAAAACCCGTTTATATTGGGTCACATCTCTATTCGCAAAGTTCCCTGGCTCCCCTCCCTCCTGCCTGGTTCCGAGCCCAGGAGCTGGCTGTGGCTTCTCCCTCCCCCATCCCCTACTCCCCATCTCATTTCCTCCCAAGTTCCTTCACTGTCCCGGCTTTGCGTCAGCCAGATTGCTCAAGCAGTTCCCCTGCCTCAAGGGCTTCTTTTCCCTTTTACCCTCCGCCTCTGCCTCTGGGGGAAGCCCTTAGTGTACCACCCCTGCCTTGAGCTTGTGGTAGGGGTGCCTTTGGGGTCTGACTCTTCCCAGAATGCCACTCCTGTGTTCCCCTGCAAGCCCCAGCAAGTTTTGCAGCCAGTAGCGCCTCAGTTGCTGCTGCCTGGATTCAACCTCATAGAAACTGTAGGCTGGGTGGGCAGGAATAGTCAAGGAAGGCTTCCCGGGAGAGGCGGCCCCCAGAATTTTTGACTTGGCAGAGAGAAGTTGGGGAACATCAGCAACTGACCACCTTTAGCTGGGCTGTGCCTTCCTCCTTTCTCTCATCTTTTCTGGGAAAATTGGGTAAAGAGAGGGGGTTGGGAGACCTAATCTTGATGGCCATTGCTTACCTGGGATCCTCATGCCCCTCACAACCACCCAGCTCCCTAGCTCTCTCCCTCTCCCCCACCCCCTCAGACTTCGAGCAGGAGTCGGGCATTGAGACAGCCATGCGCTTCAGCCCAGATGTAGCCCTGGCGGTGTCCACCACACCTGCGGTGCTGCCCACCACGAACATCCAGCCTGTGGGCACACCATTTGAAGAGCTCCCCTCTGAGCGCCCCACCCTGGAGCCAGCCACCAGCCCCCTGGTGGTGACAGAAGTCCCGGAAGAGCCCAGCCAGAGAGCCACCACCGTCTCCACTACCATGGCTACCACTGCTGCCACAAGCACAGGGGACCCGACTGTGGCCACAGTGCCTGCCACAGTGGCCACCGCCACCCCCAGCACCCCTGCAGCACCCCCTTTTACGGCCACCACTGCTGTTATAAGGACCACTGGCGTACGGAGGCTTCTGCCTCTCCCACTGACCACAGTGGCTACGGCACGGGCCACTACCCCCGAGGCGCCCTCCCCGCCCACCACGGCGGCTGTCTTGGACACCGAGGCCCCAACACCCAGGCTGGTCAGCACAGCTACCTCCCGGCCAAGAGCCCTTCCCAGGCCGGCCACCACCCAGGAGCCTGACATCCCTGAGAGGAGCACCCTGCCCCTGGGGACCACTGCCCCTGGACCCACAGAGGTGGCTCAGACCCCAACTCCAGAGACCTTCCTGACCACAATCCGGGATGAGCCAGAGGTTCCGGTGAGTGGGGGGCCCAGTGGAGACTTCGAGCTGCCAGAAGAAGAGACCACACAACCAGACACAGCCAATGAGGTGGTAGCTGTGGGAGGGGCTGCGGCCAAGGCATCATCTCCACCTGGGACACTGCCCAAGGGTGCCCGCCCGGGCCCTGGCCTCCTGGACAATGCCATCGACTCGGGCAGCTCAGCTGCTCAGCTGCCTCAGAAGAGTATCCTGGAGCGGAAGGAGGTGCTCGTAGCTGTGATTGTGGGCGGGGTGGTGGGCGCCCTCTTTGCTGCCTTCTTGGTCACACTGCTCATCTATCGTATGAAGAAAAAGGATGAGGGCAGCTACACGCTGGAGGAACCCAAGCAGGCGAGCGTCACATACCAGAAGCCTGACAAGCAGGAGGAGTTCTATGCCTAGTGGAGCCACAGTGCCTCCCTGCAGCCTCAACACCACCCTGCTGTCCAGTCCCCAGCCTGGCCCCACCAGCCCAAGCCTGGGACTGGGCCTGGAACCTGGCCCCAGTTCTTCTCTGCCCTCTCTCCCAAGGTCTGCCCAGGCTGCCAGCCTCACACAGATCTTCCCCGAGGAAGAGGGGCTGCTGCCATCTGCCCCAGACTGTGCCCTTACGAGCTCATCTCTTGTTCCCCTCATCCCTGCCACCAGTCTGGGGCTTCAGGACCTCATGTCAGATGGATGGGAGGAAGAAAGCTCCTGATTGGCTGGTGGTGGAAGAAAGGGTGGGGCTTGAGATGAGCCTGAGCCCTGACTTGGCACCCACAGTGCTCACTGAGATCTCCTTTTTGGGGCAGAGAGGCACTCAGGCTGGTTTCCAGGACAAACATTTGGTAAACACAGCCCTTGAAATCATCTAGACACTGCAACCTCTTGCTCGTATCCCAGGGCCTCTCTCTAGCTGGGTGAGAGGGTGTCCCTTGTCACCAGCCTGTTTTGTCCTGGTCTCTCTGGGGTTGTTGAATCTCTCCTCTTGCCTGCCAAGTACACATGTACCCAGACTTCATTTCTTTCTGCATCTTCCCCCAAGAAACAGCTTCCTGAGGGTGCTGGGGCAGCCACTGGTGAGGAGGGGCTGCTCTGATGTCCCTCCTATGAGGGGACTCTGCACAGACACCATTGCCCACACTATCACCATATTTTCACTC
AGTCACACACAAGACAAAAGCATGCAATGACAAAACCATACGCAATCCTGACCGCCCAGCCAATCAAGACATATCACAGAACACACGCGTCCTTCCAAGAATGTTTATCCTCATGCATCACTTACACACCCCCAGACACGTACTGCAATGCAAGTCACTAGTCATGGTCACATGACAGTGACAGTGTGGCCTCCTCCTACCCCAAATACACCCACACTCTGGCACCACACACATTGTCTCCAGCTTTCAGGCTTACTGGGGAGGGTGGAATCGAGCCAGAACAATCAGCCCATATTGGGTCCCCCTAAGTTGCCCCGTCATACTCAGTCCCATGCCATGGTGCCCACACCAACCATGCAGCCGCCAACCCCAGCCAGTGTCAGACACAATCCCATGTGGATGCACAGTCTCACTCCACATGACCTGCTCTCAATGCTGGAGGGAAACAGGCAGGCCCTTGCCTTTCTCGGAAAAAGTGTGGGGCCACAGCCCTTTTAGGGCATTGCATGCAGGTGGGCCTGGCTTCACCCCTACCTGCTTCCTCCCCACCGCAGCTGGCAGAGGGGGAGGTTTGGGGCCAGACCCCCACTAGCTGGGAGCCTGGGGGCTCCTCTAAGGCTGAGGAAGGAAATTTGGCCCCAGGTTGTTGGGGGGTCTTGGGTCTCCCAGGACGGAAGGCCCAGGGCAGGGAGGGGGCATGTGGTTGGGCTCCTTTATCTCCCTGTGTCCCCTTCCTGCTTTGAGCTAGGGGGCTGACTCTGCCTCCCAGGACACAAGTCTCCAAAGTGCCTGTGAGGGCGGGCCCTCCGCACCCTCTGCCCTCTGCCTGGCAGGCCAACCTCAGCCCACCTGCCCAGAGGCCCTCCCTGTGGACACCCCCTCACCTATTTGGCCAAACAATTCTGGCTGCAGCTTCAGGGGCCATGGCTGGAAGCAGCCCCTGCAGATCCCTCAGGCCCCGAGGTCAGGGTTTGAGGGATGAGACCAGGTGATAGTGGGGGAGGGGTTACTTCCTTTGTTACCTAGCAAGTAGGGCTATTTCCATCGGTATTTTAAATGTGGGGTCACAGATCTTTTGGGGAGGGTGTGCTTGGCAGGGGGCCTCTTGGAGCCAAAGGGATGTGGTGTGAGTTGCGATTGGCTGGCACTCACACCCCCACCCCTCACCCACATCCCAGATTCAAGTCAGGAAGGCAGGTTTTATTTCAGGGCCCTTTTCAAGATGCCCTGGCAGCAGATTTCTGCAGGATGAGGGGTAGCGGTGTGTAGGCAGTGAGGGGGAGGTTCCAGGGGCTGTCCCACAGCCTGTCTTTTCCAGGCTGGGCTCCATCTTCCAGTCCCAAAACCCTCCTTCACAGGGCCCAGAGGCTTGTGAGGAAGCCAGGTGGACCCAGCCTTAGAAGAGTGGGCATGGGGGGCCCCTGATATCTGGAGGGGGCGGGTTGGCCTCAGTCATCTTTGGAGCAGAAGGGCTGGGTCCTGGGGCCACAGACCACAAGGCTCAGCCTCCCTACCCTGCTCCCTGGGGTGCTGCTGTCTTGGAGAGCACAGCTCTGGTGAGACGGCCTGGGCAGGCCGAGGCTGAGAAACCAGGGAGGATAGAGGAGAAAAGGGCTTGGGCCCCCAGCCCCAGAAGATGCTGGACCCCAGGTGGGAGACCCAACAGTGGGTGCAGTTTCTCAGTAGGGCTGGAGCCAATGGTGGGGGTGGCCCCGGCAGGCCTGGCTCCTCACATCCCAGGGGTTGGCTTCTGATTTGGGGCTTGGGCTCCAGGCACTGGCTTCTCTTCTCTGTGTCCTTAGCATTTGAGAGAAGAGGCCAGGGGCCTTGTTCATGGATCCCTGGACCCAAGGCAGATGTCCAGGCTTTATCCTCCTGAGGATGAGGAGTCTGACCAGCCCAAATCTGCCCTGGCCGGCCTGACCGGGGCAAGGCAGTCCAAGAGAGTTCAGTGAGGACCAGCTAGGCTCTCCCAGGTGCAATGTGGGTGCAGGGCCCTCATGTCCCCCTACCCCTGCCTGTGATGGAGTGTTCTGAGGGGCTTTGGCATTTGCTGGAAGCACAGGGAGTTCCAAATGAGAGGGAGCTTCTGTGGCTTGAGAGCCTCTGGGGCCTTGGCTGCCAGAGCACGAGGCAGGCCAGGACCTGGAGAGCCCAGACCCTGTCTCCAGGAGGCCAGGAGGCCAGATGGGGGCCTTGCCTGAAAGACTGGTCCCCTTGATCGCTGGAGGCATGTGGGTGGCAACCAGGGCTGGGCAGGGCTTAGGGTGTGTGGGCCAAACCCCCCTGGGGTTGGCAAAGCCGCCTGTCAGGCCTCCTGGTGGGGGCCCCTGGACACAGGGAGCAGACCCTCTGCCTCATGGGGTAGGAGTGGCTGCCTCCTGTGTTCTCTGGATTTCTTCTCCCAACAACTACAACCCTGGACTTGCCTCCCCAGGCCTCTTGCCTGTAAATAGAAGCCCGCAAACTGTACAGATTTACAGAGGCATCGAGACTGGGCCCTGGGAGTTGCCATCTGAGAGCCGATGGCCCCAGCATCCCCCAGGTGCCTGCCTGGCACCACAGTGACCCTGGCCTCAGCGTGGCAAATGCATGTAAATATTTTTCGTAGGCAGCGTGGCTCCAGAGAGCCCCCTGAAGACAGTGTCCCTCCCTCCTGTGAGTCCTTTCTCCTGTACAGAACCTGCCTGGGGTGGGTGGGGGTCTGCCATTCCCTCCCCCAGGCCTTCCCTGCCCCTTCTCTCCCCTGTAACCTGTTTATTAACCATACCTGTCCTGAGTTCATGGCCAAAACCTTAAATAAGAAAAACAAAAGAAAAAGACAGTGGAAAAAAGAGACCAAGGCGCCTGCCCCACTGCGGGTACTCTCCTGTTCCAGCCTTGTGAAGGAACTGGTTTTGTTTTTGTTTTTTTTTTTTTTTTTTTTTTTTTGTTTGTTTGTTTTTTTAACACTTCCTGTGCTGTGCCCATTTATAAGAGGAAATAAAATTAAGCTGAAATG', u'proteinID': u'ENSP00000338346', u'strand': u'-', u'cdnaCodingEnd': 2648, u'start': 31342314, u'biotype': u'protein_coding', u'genomicCodingStart': 31346058, u'cdnaCodingStart': 1494, u'cdsLength': 1154, u'id': u'ENST00000336798', u'chromosome': u'1', u'proteinSequence': u'MAIAYLGSSCPSQPPSSLALSLSPTPSDFEQESGIETAMRFSPDVALAVSTTPAVLPTTNIQPVGTPFEELPSERPTLEPATSPLVVTEVPEEPSQRATTVSTTMATTAATSTGDPTVATVPATVATATPSTPAAPPFTATTAVIRTTGVRRLLPLPLTTVATARATTPEAPSPPTTAAVLDTEAPTPRLVSTATSRPRALPRPATTQEPDIPERSTLPLGTTAPGPTEVAQTPTPETFLTTIRDEPEVPVSGGPSGDFELPEEETTQPDTANEVVAVGGAAAKASSPPGTLPKGARPGPGLLDNAIDSGSSAAQLPQKSILERKEVLVAVIVGGVVGALFAAFLVTLLIYRMKKKDEGSYTLEEPKQASVTYQKPDKQEEFYA'}, {u'status': u'KNOWN', u'xrefs': [{u'dbDisplayName': u'Ensembl gene', u'id': u'ENSG00000162512', u'dbName': u'ensembl_gene'}, {u'dbDisplayName': u'Vega gene', u'id': u'SDC3', u'dbName': u'vega_gene'}, {u'dbDisplayName': u'Ensembl transcript', u'id': u'ENST00000339394', u'dbName': u'ensembl_transcript'}, {u'dbDisplayName': u'Ensembl protein', u'id': u'ENSP00000344468', u'dbName': u'ensembl_protein'}, {u'dbDisplayName': u'
InterPro', u'id': u'IPR003585', u'dbName': u'interpro'}, {u'dbDisplayName': u'InterPro', u'id': u'IPR027789', u'dbName': u'interpro'}, {u'dbDisplayName': u'CCDS', u'id': u'CCDS30661.1', u'dbName': u'ccds'}, {u'dbDisplayName': u'CCDS', u'id': u'CCDS30661', u'dbName': u'ccds'}, {u'dbDisplayName': u'UniProtKB/Swiss-Prot', u'id': u'O75056', u'dbName': u'uniprotkb/swissprot'}, {u'dbDisplayName': u'RefSeq peptide', u'id': u'NP_055469.3', u'dbName': u'refseq_peptide'}, {u'dbDisplayName': u'RefSeq peptide', u'id': u'NP_055469', u'dbName': u'refseq_peptide'}, {u'dbDisplayName': u'RefSeq mRNA', u'id': u'NM_014654.3', u'dbName': u'refseq_mrna'}, {u'dbDisplayName': u'RefSeq mRNA', u'id': u'NM_014654', u'dbName': u'refseq_mrna'}, {u'dbDisplayName': u'Vega transcript', u'id': u'OTTHUMT00000102017', u'dbName': u'vega_transcript'}, {u'dbDisplayName': u'Vega transcript', u'id': u'SDC3-002', u'dbName': u'vega_transcript'}, {u'dbDisplayName': u'UCSC Stable ID', u'id': u'uc001bse.2', u'dbName': u'ucsc_stable_id'}, {u'dbDisplayName': u'UCSC Stable ID', u'id': u'uc001bse', u'dbName': u'ucsc_stable_id'}, {u'dbDisplayName': u'Human Protein Atlas', u'id': u'CAB025786', u'dbName': u'human_protein_atlas'}, {u'dbDisplayName': u'Human Protein Atlas', u'id': u'CAB025786', u'dbName': u'human_protein_atlas'}, {u'dbDisplayName': u'Human Protein Atlas', u'id': u'HPA017087', u'dbName': u'human_protein_atlas'}, {u'dbDisplayName': u'Human Protein Atlas', u'id': u'HPA017087', u'dbName': u'human_protein_atlas'}, {u'dbDisplayName': u'Human Protein Atlas', u'id': u'HPA048085', u'dbName': u'human_protein_atlas'}, {u'dbDisplayName': u'European Nucleotide Archive', u'id': u'AB007937', u'dbName': u'european_nucleotide_archive'}, {u'dbDisplayName': u'European Nucleotide Archive', u'id': u'AF248634', u'dbName': u'european_nucleotide_archive'}, {u'dbDisplayName': u'European Nucleotide Archive', u'id': u'AL445235', u'dbName': u'european_nucleotide_archive'}, {u'dbDisplayName': u'European Nucleotide Archive', u'id': u'BC013974', u'dbName': u'european_nucleotide_archive'}, {u'dbDisplayName': u'GO', u'id': u'GO:0001523', u'dbName': u'go'}, {u'dbDisplayName': u'GO', u'id': u'GO:0005796', u'dbName': u'go'}, {u'dbDisplayName': u'GO', u'id': u'GO:0005886', u'dbName': u'go'}, {u'dbDisplayName': u'GO', u'id': u'GO:0005975', u'dbName': u'go'}, {u'dbDisplayName': u'GO', u'id': u'GO:0006024', u'dbName': u'go'}, {u'dbDisplayName': u'GO', u'id': u'GO:0006027', u'dbName': u'go'}, {u'dbDisplayName': u'GO', u'id': u'GO:0007603', u'dbName': u'go'}, {u'dbDisplayName': u'GO', u'id': u'GO:0009405', u'dbName': u'go'}, {u'dbDisplayName': u'GO', u'id': u'GO:0016020', u'dbName': u'go'}, {u'dbDisplayName': u'GO', u'id': u'GO:0016021', u'dbName': u'go'}, {u'dbDisplayName': u'GO', u'id': u'GO:0030198', u'dbName': u'go'}, {u'dbDisplayName': u'GO', u'id': u'GO:0030203', u'dbName': u'go'}, {u'dbDisplayName': u'GO', u'id': u'GO:0030204', u'dbName': u'go'}, {u'dbDisplayName': u'GO', u'id': u'GO:0043202', u'dbName': u'go'}, {u'dbDisplayName': u'GO', u'id': u'GO:0044281', u'dbName': u'go'}, {u'dbDisplayName': u'HGNC transcript name', u'id': u'SDC3-002', u'dbName': u'hgnc_transcript_name'}, {u'dbDisplayName': u'Vega translation', u'id': u'139895', u'dbName': u'vega_translation'}, {u'dbDisplayName': u'Vega translation', u'id': u'OTTHUMP00000040577', u'dbName': u'vega_translation'}, {u'dbDisplayName': u'GOSlim GOA', u'id': u'GO:0005575', u'dbName': u'goslim_goa'}, {u'dbDisplayName': u'GOSlim GOA', u'id': u'GO:0005622', u'dbName': u'goslim_goa'}, {u'dbDisplayName': u'GOSlim GOA', u'id': u'GO:0005623', u'dbName': u'goslim_goa'}, {u'dbDisplayName': u'GOSlim GOA', u'id': u'GO:0005737', u'dbName': u'goslim_goa'}, {u'dbDisplayName': u'GOSlim GOA', u'id': u'GO:0005764', u'dbName': u'goslim_goa'}, {u'dbDisplayName': u'GOSlim GOA', u'id': u'GO:0005773', u'dbName': u'goslim_goa'}, {u'dbDisplayName': u'GOSlim GOA', u'id': u'GO:0005794', u'dbName': u'goslim_goa'}, {u'dbDisplayName': u'GOSlim GOA', u'id': u'GO:0005886', u'dbName': u'goslim_goa'}, {u'dbDisplayName': u'GOSlim GOA', u'id': u'GO:0005975', u'dbName': u'
goslim_goa'}, {u'dbDisplayName': u'GOSlim GOA', u'id': u'GO:0006629', u'dbName': u'goslim_goa'}, {u'dbDisplayName': u'GOSlim GOA', u'id': u'GO:0006790', u'dbName': u'goslim_goa'}, {u'dbDisplayName': u'GOSlim GOA', u'id': u'GO:0007165', u'dbName': u'goslim_goa'}, {u'dbDisplayName': u'GOSlim GOA', u'id': u'GO:0008150', u'dbName': u'goslim_goa'}, {u'dbDisplayName': u'GOSlim GOA', u'id': u'GO:0009056', u'dbName': u'goslim_goa'}, {u'dbDisplayName': u'GOSlim GOA', u'id': u'GO:0009058', u'dbName': u'goslim_goa'}, {u'dbDisplayName': u'GOSlim GOA', u'id': u'GO:0030198', u'dbName': u'goslim_goa'}, {u'dbDisplayName': u'GOSlim GOA', u'id': u'GO:0043226', u'dbName': u'goslim_goa'}, {u'dbDisplayName': u'GOSlim GOA', u'id': u'GO:0044281', u'dbName': u'goslim_goa'}, {u'dbDisplayName': u'INSDC protein ID', u'id': u'AAK39969.1', u'dbName': u'insdc_protein_id'}, {u'dbDisplayName': u'INSDC protein ID', u'id': u'AAK39969', u'dbName': u'insdc_protein_id'}, {u'dbDisplayName': u'INSDC protein ID', u'id': u'BAA32313.2', u'dbName': u'insdc_protein_id'}, {u'dbDisplayName': u'INSDC protein ID', u'id': u'BAA32313', u'dbName': u'insdc_protein_id'}, {u'dbDisplayName': u'INSDC protein ID', u'id': u'CAI22245.1', u'dbName': u'insdc_protein_id'}, {u'dbDisplayName': u'INSDC protein ID', u'id': u'CAI22245', u'dbName': u'insdc_protein_id'}, {u'dbDisplayName': u'INSDC protein ID', u'id': u'CAI22250.1', u'dbName': u'insdc_protein_id'}, {u'dbDisplayName': u'INSDC protein ID', u'id': u'CAI22250', u'dbName': u'insdc_protein_id'}, {u'dbDisplayName': u'Havana translation', u'id': u'OTTHUMP00000040577', u'dbName': u'havana_translation'}, {u'dbDisplayName': u'Havana transcript', u'id': u'OTTHUMT00000102017', u'dbName': u'havana_transcript'}, {u'dbDisplayName': u'UniParc', u'id': u'UPI000045619B', u'dbName': u'uniparc'}, {u'dbDisplayName': u'U133_X3P', u'id': u'Hs2.158287.2.S1_3p_s_at', u'dbName': u'u133_x3p'}, {u'dbDisplayName': u'PrimeView', u'id': u'11739276_at', u'dbName': u'primeview'}, {u'dbDisplayName': u'HG-U133_Plus_2', u'id': u'1554864_a_at', u'dbName': u'hg_u133_plus_2'}, {u'dbDisplayName': u'UniProtKB ACC', u'id': u'O75056', u'dbName': u'uniprotkb_acc'}, {u'dbDisplayName': u'UniProtKB ID', u'id': u'SDC3_HUMAN', u'dbName': u'uniprotkb_id'}], u'end': 31381608, u'name': u'SDC3-002', u'exons': [{u'exonNumber': 1, u'end': 31381608, u'genomicCodingEnd': 31381433, u'sequence': u'CCCCGCGGCGCGCCCCGCCAGCAGCAGCAGCAGCAGCGGTGGCAGGAGCAGCCCGCGGGCCCCGGGCCCGGCCGCGGCCCCGGCCCCGGCGCCGGCCCCGTGGGCGGCCCCGGCACGGTGCGGCGGCCCCGGCTTCATGGCGGCGGCGCGGGCGCGGGCGGCGGGCGGCGGGCGGGCGCCTTTGTTCCCGAGGCGCGGCGCGCGGGGCGGCTGCTTGGCGGCGGCGCGGCCCGGCGGCTGGACCGACGCGCTCTAGGCTCGCGGGCTCCCGGCTCGGCCGCCCGGCTCCGCCTCGCAGCTCCGCGCCCACAGC', u'cdsEnd': 138, u'cdnaCodingEnd': 313, u'start': 31381296, u'phase': 0, u'strand': u'-', u'genomicCodingStart': 31381296, u'cdnaCodingStart': 176, u'cdsStart': 1, u'id': u'ENSE00001461463', u'chromosome': u'1'}, {u'exonNumber': 2, u'end': 31351587, u'genomicCodingEnd': 31351587, u'sequence': u'AGCCCGAGCCCGACCCCGAGTAGAGGTCATCCAGTTCATCATCGGGAAAGGAGTCATCATCCCCAGAGCCCTCCAGGTCCACGGGTCTCTCGAAGTTCTCACTGCGCCAGCGCTGGGC', u'cdsEnd': 256, u'cdnaCodingEnd': 431, u'start': 31351470, u'phase': 0, u'strand': u'-', u'genomicCodingStart': 31351470, u'cdnaCodingStart': 314, u'cdsStart': 139, u'id': u'ENSE00003606923', u'chromosome': u'1'}, {u'exonNumber': 3, u'end': 31350012, u'genomicCodingEnd': 31350012, u'sequence': u'CTGAGCCACCTCTGTGGGTCCAGGGGCAGTGGTCCCCAGGGGCAGGGTGCTCCTCTCAGGGATGTCAGGCTCCTGGGTGGTGGCCGGCCTGGGAAGGGCTCTTGGCCGGGAGGTAGCTGTGCTGACCAGCCTGGGTGTTGGGGCCTCGGTGTCCAAGACAGCCGCCGTGGTGGGCGGGGAGGGCGCCTCGGGGGTAGTGGCCCGTGCCGTAGCCACTGTGGTCAGTGGGAGAGGCAGAAGCCTCCGTACGCCAGTGGTCCTTATAACAGCAGTGGTGGCCGTAAAAGGGGGTGCTGCAGGGGTGCTGGGGGTGGCGGTGGCCACTGTGGCAGGCACTGTGGCCACAGTCGGGTCCCCTGTGCTTGTGGCAGCAGTGGTAGCCATGGTAGTGGAGACGGTGGTGGCTCTCTGGCTGGGCTCTTCCGGGACTTCTGTCACCACCAGGGGGCTGGTGGCTGGCTCCAGGGTGGGGCGCTCAGAGGGGAGCTCTTCAAATGGTGTGCCCACAGGCTGGATGTTCGTGGTGGGCAGCACCGCAGGTGTGGTGGACACCGCCAGGGCTACATCTGGGCTGAAGCGCATGGCTGTCTCAATGCCCGACTCCTGCTCGAAGT', u'cdsEnd': 870, u'cdnaCodingEnd': 1045, u'start': 31349399, u'phase': 
2, u'strand': u'-', u'genomicCodingStart': 31349399, u'cdnaCodingStart': 432, u'cdsStart': 257, u'id': u'ENSE00001399392', u'chromosome': u'1'}, {u'exonNumber': 4, u'end': 31347435, u'genomicCodingEnd': 31347435, u'sequence': u'CTACGAGCACCTCCTTCCGCTCCAGGATACTCTTCTGAGGCAGCTGAGCAGCTGAGCTGCCCGAGTCGATGGCATTGTCCAGGAGGCCAGGGCCCGGGCGGGCACCCTTGGGCAGTGTCCCAGGTGGAGATGATGCCTTGGCCGCAGCCCCTCCCACAGCTACCACCTCATTGGCTGTGTCTGGTTGTGTGGTCTCTTCTTCTGGCAGCTCGAAGTCTCCACTGGGCCCCCCACTCACCGGAACCTCTGGCTCATCCCGGATTGTGGTCAGGAAGGTCTCTGGAGTTGGGGT', u'cdsEnd': 1162, u'cdnaCodingEnd': 1337, u'start': 31347144, u'phase': 0, u'strand': u'-', u'genomicCodingStart': 31347144, u'cdnaCodingStart': 1046, u'cdsStart': 871, u'id': u'ENSE00001065952', u'chromosome': u'1'}, {u'exonNumber': 5, u'end': 31346224, u'genomicCodingEnd': 31346224, u'sequence': u'GCTTGGGCTGGTGGGGCCAGGCTGGGGACTGGACAGCAGGGTGGTGTTGAGGCTGCAGGGAGGCACTGTGGCTCCACTAGGCATAGAACTCCTCCTGCTTGTCAGGCTTCTGGTATGTGACGCTCGCCTGCTTGGGTTCCTCCAGCGTGTAGCTGCCCTCATCCTTTTTCTTCATACGATAGATGAGCAGTGTGACCAAGAAGGCAGCAAAGAGGGCGCCCACCACCCCGCCCACAATCACAG', u'cdsEnd': 1329, u'cdnaCodingEnd': 1504, u'start': 31345982, u'phase': 2, u'strand': u'-', u'genomicCodingStart': 31346058, u'cdnaCodingStart': 1338, u'cdsStart': 1163, u'id': u'ENSE00001952023', u'chromosome': u'1'}], u'genomicCodingEnd': 31381433, u'cDnaSequence': u'GCTGTGGGCGCGGAGCTGCGAGGCGGAGCCGGGCGGCCGAGCCGGGAGCCCGCGAGCCTAGAGCGCGTCGGTCCAGCCGCCGGGCCGCGCCGCCGCCAAGCAGCCGCCCCGCGCGCCGCGCCTCGGGAACAAAGGCGCCCGCCCGCCGCCCGCCGCCCGCGCCCGCGCCGCCGCCATGAAGCCGGGGCCGCCGCACCGTGCCGGGGCCGCCCACGGGGCCGGCGCCGGGGCCGGGGCCGCGGCCGGGCCCGGGGCCCGCGGGCTGCTCCTGCCACCGCTGCTGCTGCTGCTGCTGGCGGGGCGCGCCGCGGGGGCCCAGCGCTGGCGCAGTGAGAACTTCGAGAGACCCGTGGACCTGGAGGGCTCTGGGGATGATGACTCCTTTCCCGATGATGAACTGGATGACCTCTACTCGGGGTCGGGCTCGGGCTACTTCGAGCAGGAGTCGGGCATTGAGACAGCCATGCGCTTCAGCCCAGATGTAGCCCTGGCGGTGTCCACCACACCTGCGGTGCTGCCCACCACGAACATCCAGCCTGTGGGCACACCATTTGAAGAGCTCCCCTCTGAGCGCCCCACCCTGGAGCCAGCCACCAGCCCCCTGGTGGTGACAGAAGTCCCGGAAGAGCCCAGCCAGAGAGCCACCACCGTCTCCACTACCATGGCTACCACTGCTGCCACAAGCACAGGGGACCCGACTGTGGCCACAGTGCCTGCCACAGTGGCCACCGCCACCCCCAGCACCCCTGCAGCACCCCCTTTTACGGCCACCACTGCTGTTATAAGGACCACTGGCGTACGGAGGCTTCTGCCTCTCCCACTGACCACAGTGGCTACGGCACGGGCCACTACCCCCGAGGCGCCCTCCCCGCCCACCACGGCGGCTGTCTTGGACACCGAGGCCCCAACACCCAGGCTGGTCAGCACAGCTACCTCCCGGCCAAGAGCCCTTCCCAGGCCGGCCACCACCCAGGAGCCTGACATCCCTGAGAGGAGCACCCTGCCCCTGGGGACCACTGCCCCTGGACCCACAGAGGTGGCTCAGACCCCAACTCCAGAGACCTTCCTGACCACAATCCGGGATGAGCCAGAGGTTCCGGTGAGTGGGGGGCCCAGTGGAGACTTCGAGCTGCCAGAAGAAGAGACCACACAACCAGACACAGCCAATGAGGTGGTAGCTGTGGGAGGGGCTGCGGCCAAGGCATCATCTCCACCTGGGACACTGCCCAAGGGTGCCCGCCCGGGCCCTGGCCTCCTGGACAATGCCATCGACTCGGGCAGCTCAGCTGCTCAGCTGCCTCAGAAGAGTATCCTGGAGCGGAAGGAGGTGCTCGTAGCTGTGATTGTGGGCGGGGTGGTGGGCGCCCTCTTTGCTGCCTTCTTGGTCACACTGCTCATCTATCGTATGAAGAAAAAGGATGAGGGCAGCTACACGCTGGAGGAACCCAAGCAGGCGAGCGTCACATACCAGAAGCCTGACAAGCAGGAGGAGTTCTATGCCTAGTGGAGCCACAGTGCCTCCCTGCAGCCTCAACACCACCCTGCTGTCCAGTCCCCAGCCTGGCCCCACCAGCCCAAGC', u'proteinID': u'ENSP00000344468', u'strand': u'-', u'cdnaCodingEnd': 1504, u'start': 31345982, u'biotype': u'protein_coding', u'genomicCodingStart': 31346058, u'cdnaCodingStart': 176, u'cdsLength': 1328, u'annotationFlags': [u'CCDS'], u'id': u'ENST00000339394', u'chromosome': u'1', u'proteinSequence': u'MKPGPPHRAGAAHGAGAGAGAAAGPGARGLLLPPLLLLLLAGRAAGAQRWRSENFERPVDLEGSGDDDSFPDDELDDLYSGSGSGYFEQESGIETAMRFSPDVALAVSTTPAVLPTTNIQPVGTPFEELPSERPTLEPATSPLVVTEVPEEPSQRATTVSTTMATTAATSTGDPTVATVPATVATATPSTPAAPPFTATTAVIRTTGVRRLLPLPLTTVATARATTPEAPSPPTTAAVLDTEAPTPRLVSTATSRPRALPRPATTQEPDIPERSTLPLGTTAPGPTEVAQTPTPETFLTTIRDEPEVPVSGGPSGDFELPEEETTQPDTANEVVAVGGAAAKASSPPGTLPKGARPGPGLLDNAIDSGSSAAQLPQKSILERKEVLVAVIVGGVVGALFAAFLVTLLIYRMKKKDEGSYTLEEPKQASVTYQKPDKQEEFYA'}, {u'status': u'KNOWN', u'xrefs': [{u'dbDisplayName': u'Ensembl gene', u'id': u'ENSG00000162512', u'dbName': u'ensembl_gene'}, {u'dbDisplayName': u'Vega gene', u'id': u'SDC3', u'dbName': u'vega_gene'}, {u'dbDisplayName': u'Ensembl transcript', u'id': u'ENST00000471567', u'dbName': u'ensembl_transcript'}, {u'dbDisplayName': u'Vega transcript', u'id': u'OTTHUMT00000102018', u'dbName': u'vega_transcript'}, {u'dbDisplayName': 
u'Vega transcript', u'id': u'SDC3-003', u'dbName': u'vega_transcript'}, {u'dbDisplayName': u'HGNC transcript name', u'id': u'SDC3-003', u'dbName': u'hgnc_transcript_name'}, {u'dbDisplayName': u'Havana transcript', u'id': u'OTTHUMT00000102018', u'dbName': u'havana_transcript'}], u'end': 31354276, u'name': u'SDC3-003', u'exons': [{u'exonNumber': 1, u'end': 31354276, u'genomicCodingEnd': 0, u'sequence': u'CTCACCAAGGCCCACAACACGGACCCACCGCCATGGCCACGTATGTTCCCTAAACACACATCGCTCCTAGAC', u'cdsEnd': 0, u'cdnaCodingEnd': 0, u'start': 31354205, u'phase': -1, u'strand': u'-', u'genomicCodingStart': 0, u'cdnaCodingStart': 0, u'cdsStart': 0, u'id': u'ENSE00001816101', u'chromosome': u'1'}, {u'exonNumber': 2, u'end': 31351587, u'genomicCodingEnd': 0, u'sequence': u'AGCCCGAGCCCGACCCCGAGTAGAGGTCATCCAGTTCATCATCGGGAAAGGAGTCATCATCCCCAGAGCCCTCCAGGTCCACGGGTCTCTCGAAGTTCTCACTGCGCCAGCGCTGGGC', u'cdsEnd': 0, u'cdnaCodingEnd': 0, u'start': 31351470, u'phase': -1, u'strand': u'-', u'genomicCodingStart': 0, u'cdnaCodingStart': 0, u'cdsStart': 0, u'id': u'ENSE00003586093', u'chromosome': u'1'}, {u'exonNumber': 3, u'end': 31350012, u'genomicCodingEnd': 0, u'sequence': u'CTGTGGTCAGTGGGAGAGGCAGAAGCCTCCGTACGCCAGTGGTCCTTATAACAGCAGTGGTGGCCGTAAAAGGGGGTGCTGCAGGGGTGCTGGGGGTGGCGGTGGCCACTGTGGCAGGCACTGTGGCCACAGTCGGGTCCCCTGTGCTTGTGGCAGCAGTGGTAGCCATGGTAGTGGAGACGGTGGTGGCTCTCTGGCTGGGCTCTTCCGGGACTTCTGTCACCACCAGGGGGCTGGTGGCTGGCTCCAGGGTGGGGCGCTCAGAGGGGAGCTCTTCAAATGGTGTGCCCACAGGCTGGATGTTCGTGGTGGGCAGCACCGCAGGTGTGGTGGACACCGCCAGGGCTACATCTGGGCTGAAGCGCATGGCTGTCTCAATGCCCGACTCCTGCTCGAAGT', u'cdsEnd': 0, u'cdnaCodingEnd': 0, u'start': 31349614, u'phase': -1, u'strand': u'-', u'genomicCodingStart': 0, u'cdnaCodingStart': 0, u'cdsStart': 0, u'id': u'ENSE00001662868', u'chromosome': u'1'}], u'genomicCodingEnd': 0, u'cDnaSequence': u'GTCTAGGAGCGATGTGTGTTTAGGGAACATACGTGGCCATGGCGGTGGGTCCGTGTTGTGGGCCTTGGTGAGGCCCAGCGCTGGCGCAGTGAGAACTTCGAGAGACCCGTGGACCTGGAGGGCTCTGGGGATGATGACTCCTTTCCCGATGATGAACTGGATGACCTCTACTCGGGGTCGGGCTCGGGCTACTTCGAGCAGGAGTCGGGCATTGAGACAGCCATGCGCTTCAGCCCAGATGTAGCCCTGGCGGTGTCCACCACACCTGCGGTGCTGCCCACCACGAACATCCAGCCTGTGGGCACACCATTTGAAGAGCTCCCCTCTGAGCGCCCCACCCTGGAGCCAGCCACCAGCCCCCTGGTGGTGACAGAAGTCCCGGAAGAGCCCAGCCAGAGAGCCACCACCGTCTCCACTACCATGGCTACCACTGCTGCCACAAGCACAGGGGACCCGACTGTGGCCACAGTGCCTGCCACAGTGGCCACCGCCACCCCCAGCACCCCTGCAGCACCCCCTTTTACGGCCACCACTGCTGTTATAAGGACCACTGGCGTACGGAGGCTTCTGCCTCTCCCACTGACCACAG', u'strand': u'-', u'cdnaCodingEnd': 0, u'start': 31349614, u'biotype': u'processed_transcript', u'genomicCodingStart': 0, u'cdnaCodingStart': 0, u'cdsLength': 0, u'id': u'ENST00000471567', u'chromosome': u'1'}, {u'status': u'KNOWN', u'xrefs': [{u'dbDisplayName': u'Ensembl gene', u'id': u'ENSG00000162512', u'dbName': u'ensembl_gene'}, {u'dbDisplayName': u'Vega gene', u'id': u'SDC3', u'dbName': u'vega_gene'}, {u'dbDisplayName': u'Ensembl transcript', u'id': u'ENST00000487984', u'dbName': u'ensembl_transcript'}, {u'dbDisplayName': u'Vega transcript', u'id': u'OTTHUMT00000102019', u'dbName': u'vega_transcript'}, {u'dbDisplayName': u'Vega transcript', u'id': u'SDC3-004', u'dbName': u'vega_transcript'}, {u'dbDisplayName': u'HGNC transcript name', u'id': u'SDC3-004', u'dbName': u'hgnc_transcript_name'}, {u'dbDisplayName': u'Havana transcript', u'id': u'OTTHUMT00000102019', u'dbName': u'havana_transcript'}], u'end': 31353616, u'name': u'SDC3-004', u'exons': [{u'exonNumber': 1, u'end': 31353616, u'genomicCodingEnd': 0, u'sequence': u'CTGGGATGCTCAGCGGGAACTTAATGCGAGGACACCTGGGACCTGCAGGCATGGGCGCTGGGACTCATGAGGCCCTCTCAGGAACACTACAGAGGGGGTGCTGGTAGCTGCAACTCCCAGAGGGGACAGAGAAATAGGGGTTGGGGAACGGAGCCTGGGAGGCAGCAG', u'cdsEnd': 0, u'cdnaCodingEnd': 0, u'start': 31353449, u'phase': -1, u'strand': u'-', u'genomicCodingStart': 0, u'cdnaCodingStart': 0, u'cdsStart': 0, u'id': u'ENSE00001834250', u'chromosome': u'1'}, {u'exonNumber': 2, u'end': 31352861, u'genomicCodingEnd': 0, u'sequence': u'CTAAAAGCAGCCACAGAGGGCTCAGCGTGTCAGCATGC', u'cdsEnd': 0, u'cdnaCodingEnd': 0, u'start': 31352824, u'phase': -1, u'strand': u'-', u'genomicCodingStart': 0, u'cdnaCodingStart': 0, u'cdsStart': 0, u'id': u'ENSE00001821204'
, u'chromosome': u'1'}, {u'exonNumber': 3, u'end': 31351859, u'genomicCodingEnd': 0, u'sequence': u'CTGGGGTCCCATCCCAGAAGGCTTTCAGTGTCTGGCTGATGACTTTCTCTTAGAAACTGGTCATTTTTCATCTTGACTGCACAT', u'cdsEnd': 0, u'cdnaCodingEnd': 0, u'start': 31351776, u'phase': -1, u'strand': u'-', u'genomicCodingStart': 0, u'cdnaCodingStart': 0, u'cdsStart': 0, u'id': u'ENSE00001827808', u'chromosome': u'1'}, {u'exonNumber': 4, u'end': 31351587, u'genomicCodingEnd': 0, u'sequence': u'TCATCATCCCCAGAGCCCTCCAGGTCCACGGGTCTCTCGAAGTTCTCACTGCGCCAGCGCTGGGC', u'cdsEnd': 0, u'cdnaCodingEnd': 0, u'start': 31351523, u'phase': -1, u'strand': u'-', u'genomicCodingStart': 0, u'cdnaCodingStart': 0, u'cdsStart': 0, u'id': u'ENSE00001905973', u'chromosome': u'1'}], u'genomicCodingEnd': 0, u'cDnaSequence': u'CTGCTGCCTCCCAGGCTCCGTTCCCCAACCCCTATTTCTCTGTCCCCTCTGGGAGTTGCAGCTACCAGCACCCCCTCTGTAGTGTTCCTGAGAGGGCCTCATGAGTCCCAGCGCCCATGCCTGCAGGTCCCAGGTGTCCTCGCATTAAGTTCCCGCTGAGCATCCCAGGCATGCTGACACGCTGAGCCCTCTGTGGCTGCTTTTAGATGTGCAGTCAAGATGAAAAATGACCAGTTTCTAAGAGAAAGTCATCAGCCAGACACTGAAAGCCTTCTGGGATGGGACCCCAGGCCCAGCGCTGGCGCAGTGAGAACTTCGAGAGACCCGTGGACCTGGAGGGCTCTGGGGATGATGA', u'strand': u'-', u'cdnaCodingEnd': 0, u'start': 31351523, u'biotype': u'processed_transcript', u'genomicCodingStart': 0, u'cdnaCodingStart': 0, u'cdsLength': 0, u'id': u'ENST00000487984', u'chromosome': u'1'}], u'id': u'ENSG00000162512', u'chromosome': u'1', u'description': u'syndecan 3 [Source:HGNC Symbol;Acc:HGNC:10660]'}
```

# genome_info

General chromosome info:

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
                  "required": [
                    "end", 
                    "name", 
                    "stain", 
                    "start"
                  ], 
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
          "required": [
            "cytobands", 
            "end", 
            "isCircular", 
            "name", 
            "size", 
            "start"
          ], 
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
                  "required": [
                    "end", 
                    "name", 
                    "stain", 
                    "start"
                  ], 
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
          "required": [
            "cytobands", 
            "end", 
            "isCircular", 
            "name", 
            "size", 
            "start"
          ], 
          "type": "object"
        }
      ], 
      "type": "array"
    }
  }, 
  "required": [
    "chromosomes", 
    "species", 
    "supercontigs"
  ], 
  "type": "object"
}
```

Please, find below an example of a document stored in the gene collection. Tip: you can copy-paste the code below into a json editor to improve visualization (e.g. http://jsoneditoronline.org/):

```
{u'supercontigs': [{u'end': 67740324, u'name': u'HSCHR13_CTG1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 67740324, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 67740324}, {u'end': 163231, u'name': u'HSCHR10_CTG9', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 163231, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 163231}, {u'end': 432327, u'name': u'HSCHR1_CTG14', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 432327, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 432327}, {u'end': 9412842, u'name': u'HSCHR17_CTG3_1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 9412842, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 9412842}, {u'end': 15894584, u'name': u'HSCHR19_CTG3', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 15894584, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 15894584}, {u'end': 41001, u'name': u'GL000206.1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 41001, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 41001}, {u'end': 81310, u'name': u'GL000204.1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 81310, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 81310}, {u'end': 38154, u'name': u'GL000246.1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 38154, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 38154}, {u'end': 4867933, u'name': u'HSCHRY_CTG11', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 4867933, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 4867933}, {u'end': 3818133, u'name': u'HSCHR9_CTG37', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 3818133, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 3818133}, {u'end': 595518, u'name': u'HSCHR9_CTG15', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 595518, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 595518}, {u'end': 2212114, u'name': u'HSCHR15_CTG1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 2212114, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 2212114}, {u'end': 66393, u'name': u'HSCHRY_CTG12', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 66393, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 66393}, {u'end': 131056, u'name': u'HSCHR21_CTG1045', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 131056, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 131056}, {u'end': 36556, u'name': u'HSCHRX_CTG4', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 36556, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 36556}, {u'end': 1413146, u'name': u'HSCHR4_CTG1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 1413146, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 1413146}, {u'end': 731068, u'name': u'HSCHR2_CTG7_1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 731068, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 731068}, {u'end': 38914, u'name': u'GL000196.1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 38914, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 38914}, {u'end': 16558170, u'name': u'HSCHR1_CTG8', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 16558170, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 16558170}, {u'end': 186861, u'name': u'GL000222.1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 186861, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 186861}, {u'end': 17486919, u'name': u'HSCHR15_CTG10', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 17486919, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 17486919}, {u'end': 471702, u'name': u'HSCHR9_CTG27', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 471702, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 471702}, {u'end': 5474738, u'name': u'HSCHRX_CTG15', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 5474738, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 5474738}, {u'end': 62237592, u'name': u'HSCHR9_CTG35', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 
62237592, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 62237592}, {u'end': 1436161, u'name': u'HSCHR17_CTG9', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 1436161, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 1436161}, {u'end': 714667, u'name': u'HSCHR2_CTG7', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 714667, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 714667}, {u'end': 66110270, u'name': u'HSCHR3_CTG1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 66110270, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 66110270}, {u'end': 547496, u'name': u'GL000192.1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 547496, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 547496}, {u'end': 3661581, u'name': u'HSCHR22_CTG3', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 3661581, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 3661581}, {u'end': 15400898, u'name': u'HSCHR18_CTG1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 15400898, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 15400898}, {u'end': 4072029, u'name': u'HSCHR10_CTG5', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 4072029, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 4072029}, {u'end': 38440852, u'name': u'HSCHR8_CTG6', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 38440852, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 38440852}, {u'end': 7455758, u'name': u'HSCHR4_CTG6', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 7455758, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 7455758}, {u'end': 90085, u'name': u'GL000198.1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 90085, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 90085}, {u'end': 12094741, u'name': u'HSCHRX_CTG8', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 12094741, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 12094741}, {u'end': 184355, u'name': u'HSCHR21_CTG1042', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 184355, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 184355}, {u'end': 4567205, u'name': u'HSCHR8_CTG2', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 4567205, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 4567205}, {u'end': 259514, u'name': u'HSCHR1_CTG32', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 259514, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 259514}, {u'end': 754004, u'name': u'HSCHRX_CTG6', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 754004, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 754004}, {u'end': 171176, u'name': u'HSCHR4_CTG8', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 171176, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 171176}, {u'end': 6178498, u'name': u'HSCHRX_CTG16', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 6178498, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 6178498}, {u'end': 19913, u'name': u'GL000229.1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 19913, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 19913}, {u'end': 57411349, u'name': u'HSCHR1_CTG31', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 57411349, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 57411349}, {u'end': 398739, u'name': u'HSCHR1_CTG12', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 398739, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 398739}, {u'end': 347932, u'name': u'HSCHR1_CTG21', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 347932, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 347932}, {u'end': 128374, u'name': u'GL000227.1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 128374, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 128374}, {u'end': 4758029, u'name': u'HSCHR7_CTG7', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 4758029, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 4758029}, {u'end': 4262, u'name': u'
GL000207.1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 4262, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 4262}, {u'end': 224781, u'name': u'HSCHR1_CTG19', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 224781, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 224781}, {u'end': 161802, u'name': u'GL000220.1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 161802, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 161802}, {u'end': 77412220, u'name': u'HSCHR7_CTG4_4', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 77412220, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 77412220}, {u'end': 209483, u'name': u'HSCHR21_CTG1044', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 209483, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 209483}, {u'end': 126477, u'name': u'HSCHR1_CTG17', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 126477, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 126477}, {u'end': 36813976, u'name': u'HSCHRX_CTG12', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 36813976, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 36813976}, {u'end': 2371741, u'name': u'HSCHRX_CTG10', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 2371741, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 2371741}, {u'end': 157546, u'name': u'HSCHR9_CTG18', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 157546, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 157546}, {u'end': 401038, u'name': u'HSCHR9_CTG3', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 401038, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 401038}, {u'end': 7286004, u'name': u'HSCHR19_CTG1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 7286004, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 7286004}, {u'end': 179693, u'name': u'GL000224.1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 179693, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 179693}, {u'end': 256182, u'name': u'HSCHR7_CTG4_2', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 256182, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 256182}, {u'end': 1821999, u'name': u'HSCHR13_CTG3', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 1821999, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 1821999}, {u'end': 41933, u'name': u'GL000240.1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 41933, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 41933}, {u'end': 503352, u'name': u'HSCHR11_CTG3', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 503352, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 503352}, {u'end': 276367, u'name': u'HSCHRY_CTG8', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 276367, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 276367}, {u'end': 39939, u'name': u'GL000238.1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 39939, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 39939}, {u'end': 13107153, u'name': u'HSCHR12_CTG4', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 13107153, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 13107153}, {u'end': 1291194, u'name': u'HSCHR19_CTG2', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 1291194, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 1291194}, {u'end': 164239, u'name': u'GL000213.1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 164239, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 164239}, {u'end': 27616818, u'name': u'HSCHR12_CTG2', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 27616818, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 27616818}, {u'end': 39439245, u'name': u'HSCHR2_CTG9', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 39439245, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 39439245}, {u'end': 40531, u'name': u'GL000234.1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 40531, u'name': u''}], u'start': 1, u'isCircular':
 0, u'size': 40531}, {u'end': 5748237, u'name': u'HSCHR2_CTG12_1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 5748237, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 5748237}, {u'end': 211173, u'name': u'GL000225.1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 211173, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 211173}, {u'end': 50360631, u'name': u'HSCHR7_CTG1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 50360631, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 50360631}, {u'end': 871434, u'name': u'HSCHR8_CTG9', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 871434, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 871434}, {u'end': 34821, u'name': u'HSCHRX_CTG1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 34821, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 34821}, {u'end': 25716533, u'name': u'HSCHR5_CTG5', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 25716533, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 25716533}, {u'end': 36422, u'name': u'GL000247.1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 36422, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 36422}, {u'end': 34474, u'name': u'GL000235.1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 34474, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 34474}, {u'end': 75224524, u'name': u'HSCHR6_CTG5', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 75224524, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 75224524}, {u'end': 46395641, u'name': u'HSCHR5_CTG1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 46395641, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 46395641}, {u'end': 129889, u'name': u'HSCHR21_CTG1043', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 129889, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 129889}, {u'end': 3353625, u'name': u'HSCHR1_CTG26', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 3353625, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 3353625}, {u'end': 952205, u'name': u'HSCHR10_CTG7', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 952205, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 952205}, {u'end': 191469, u'name': u'GL000194.1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 191469, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 191469}, {u'end': 2104828, u'name': u'HSCHR15_CTG9', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 2104828, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 2104828}, {u'end': 376183, u'name': u'HSCHR9_CTG28', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 376183, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 376183}, {u'end': 71516776, u'name': u'HSCHR12_CTG2_1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 71516776, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 71516776}, {u'end': 98295, u'name': u'HSCHRY_CTG11_1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 98295, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 98295}, {u'end': 161147, u'name': u'GL000218.1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 161147, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 161147}, {u'end': 14971680, u'name': u'HSCHRX_CTG11_1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 14971680, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 14971680}, {u'end': 829789, u'name': u'HSCHR22_CTG8', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 829789, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 829789}, {u'end': 234339, u'name': u'HSCHR20_CTG1_1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 234339, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 234339}, {u'end': 21169982, u'name': u'HSCHR17_CTG2', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 21169982, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 21169982}, {u'end': 180455, u'name': u'GL000223.1', u'cytobands': [{u'start': 1, u'stain': u'
gneg', u'end': 180455, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 180455}, {u'end': 5594590, u'name': u'HSCHR15_CTG4', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 5594590, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 5594590}, {u'end': 27386, u'name': u'GL000231.1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 27386, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 27386}, {u'end': 952154, u'name': u'HSCHR2_CTG15', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 952154, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 952154}, {u'end': 1112651, u'name': u'HSCHR16_CTG3', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 1112651, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 1112651}, {u'end': 31697033, u'name': u'HSCHR8_CTG3', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 31697033, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 31697033}, {u'end': 155397, u'name': u'GL000221.1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 155397, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 155397}, {u'end': 3915179, u'name': u'HSCHR3_CTG3', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 3915179, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 3915179}, {u'end': 1936434, u'name': u'HSCHR9_CTG39', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 1936434, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 1936434}, {u'end': 159169, u'name': u'GL000209.1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 159169, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 159169}, {u'end': 100537107, u'name': u'HSCHR3_CTG2_1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 100537107, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 100537107}, {u'end': 281920, u'name': u'HSCHR21_CTG1047', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 281920, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 281920}, {u'end': 174765, u'name': u'HSCHR9_CTG29', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 174765, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 174765}, {u'end': 88289540, u'name': u'HSCHR14_CTG1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 88289540, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 88289540}, {u'end': 43341, u'name': u'GL000243.1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 43341, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 43341}, {u'end': 989829, u'name': u'HSCHR10_CTG10', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 989829, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 989829}, {u'end': 86563, u'name': u'HSCHRX_CTG2', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 86563, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 86563}, {u'end': 7129876, u'name': u'HSCHR12_CTG1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 7129876, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 7129876}, {u'end': 172294, u'name': u'GL000216.1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 172294, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 172294}, {u'end': 153649, u'name': u'HSCHR1_CTG2', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 153649, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 153649}, {u'end': 681176, u'name': u'HSCHRX_CTG9', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 681176, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 681176}, {u'end': 31409461, u'name': u'HSCHR20_CTG2', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 31409461, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 31409461}, {u'end': 42425989, u'name': u'HSCHR1_CTG34', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 42425989, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 42425989}, {u'end': 39401, u'name': u'HSCHRY_CTG10', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 39401, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 39401}, {u'end': 33800377, u'name'
: u'HSCHR6_CTG3', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 33800377, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 33800377}, {u'end': 169874, u'name': u'GL000199.1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 169874, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 169874}, {u'end': 38502, u'name': u'GL000249.1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 38502, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 38502}, {u'end': 174588, u'name': u'GL000205.1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 174588, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 174588}, {u'end': 6136098, u'name': u'HSCHRX_CTG11', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 6136098, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 6136098}, {u'end': 179198, u'name': u'GL000219.1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 179198, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 179198}, {u'end': 490233, u'name': u'HSCHR21_CTG1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 490233, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 490233}, {u'end': 58606137, u'name': u'HSCHR8_CTG7', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 58606137, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 58606137}, {u'end': 37498, u'name': u'GL000203.1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 37498, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 37498}, {u'end': 28617430, u'name': u'HSCHR21_CTG1_1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 28617430, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 28617430}, {u'end': 58720166, u'name': u'HSCHR6_CTG1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 58720166, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 58720166}, {u'end': 40103, u'name': u'GL000202.1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 40103, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 40103}, {u'end': 6758678, u'name': u'HSCHR10_CTG13', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 6758678, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 6758678}, {u'end': 1139474, u'name': u'HSCHR9_CTG21', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 1139474, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 1139474}, {u'end': 178933, u'name': u'HSCHR9_CTG34', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 178933, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 178933}, {u'end': 465318, u'name': u'HSCHR9_CTG14', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 465318, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 465318}, {u'end': 25443670, u'name': u'HSCHR13_CTG2', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 25443670, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 25443670}, {u'end': 68452323, u'name': u'HSCHR2_CTG6', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 68452323, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 68452323}, {u'end': 34980018, u'name': u'HSCHRX_CTG7', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 34980018, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 34980018}, {u'end': 29755346, u'name': u'HSCHR22_CTG4', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 29755346, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 29755346}, {u'end': 158462, u'name': u'HSCHR9_CTG26', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 158462, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 158462}, {u'end': 36651, u'name': u'GL000245.1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 36651, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 36651}, {u'end': 5114336, u'name': u'HSCHR21_CTG2', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 5114336, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 5114336}, {u'end': 78698, u'name': u'HSCHR1_CTG20', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 78698, u'name': u''}], u'start': 1, 
u'isCircular': 0, u'size': 78698}, {u'end': 296626, u'name': u'HSCHR17_CTG1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 296626, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 296626}, {u'end': 263307, u'name': u'HSCHR10_CTG8', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 263307, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 263307}, {u'end': 3323900, u'name': u'HSCHR1_CTG3', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 3323900, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 3323900}, {u'end': 24234584, u'name': u'HSCHR3_CTG2', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 24234584, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 24234584}, {u'end': 31387201, u'name': u'HSCHR19_CTG3_1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 31387201, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 31387201}, {u'end': 27775034, u'name': u'HSCHRX_CTG14', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 27775034, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 27775034}, {u'end': 450681, u'name': u'HSCHR9_CTG20', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 450681, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 450681}, {u'end': 44983201, u'name': u'HSCHR17_CTG4', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 44983201, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 44983201}, {u'end': 596398, u'name': u'HSCHR17_CTG3', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 596398, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 596398}, {u'end': 80121, u'name': u'HSCHRX_CTG5', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 80121, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 80121}, {u'end': 42003582, u'name': u'HSCHR16_CTG3_1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 42003582, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 42003582}, {u'end': 2114622, u'name': u'HSCHRX_CTG13', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 2114622, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 2114622}, {u'end': 2380241, u'name': u'HSCHR2_CTG16', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 2380241, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 2380241}, {u'end': 766173, u'name': u'HSCHRX_CTG3', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 766173, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 766173}, {u'end': 499094, u'name': u'HSCHR9_CTG17', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 499094, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 499094}, {u'end': 185320, u'name': u'HSCHR1_CTG27', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 185320, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 185320}, {u'end': 41593379, u'name': u'HSCHR11_CTG4', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 41593379, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 41593379}, {u'end': 90908613, u'name': u'HSCHR1_CTG11', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 90908613, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 90908613}, {u'end': 1702151, u'name': u'HSCHR20_CTG5', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 1702151, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 1702151}, {u'end': 647850, u'name': u'HSCHR22_CTG2', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 647850, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 647850}, {u'end': 45941, u'name': u'GL000233.1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 45941, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 45941}, {u'end': 1198162, u'name': u'HSCHR9_CTG8', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 1198162, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 1198162}, {u'end': 79420533, u'name': u'HSCHR10_CTG11', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 79420533, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 79420533}, {u'end': 15008, u'name': u'GL000226.1', u'
cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 15008, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 15008}, {u'end': 556644, u'name': u'HSCHR7_CTG4_3', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 556644, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 556644}, {u'end': 187806, u'name': u'HSCHR9_CTG33', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 187806, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 187806}, {u'end': 334079, u'name': u'HSCHR15_CTG2', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 334079, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 334079}, {u'end': 426764, u'name': u'HSCHR1_CTG16', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 426764, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 426764}, {u'end': 182411, u'name': u'HSCHR1_CTG36', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 182411, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 182411}, {u'end': 43523, u'name': u'GL000242.1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 43523, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 43523}, {u'end': 166566, u'name': u'GL000211.1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 166566, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 166566}, {u'end': 7464649, u'name': u'HSCHR8_CTG1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 7464649, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 7464649}, {u'end': 213955, u'name': u'HSCHR13_CTG4', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 213955, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 213955}, {u'end': 4823389, u'name': u'HSCHR2_CTG5', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 4823389, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 4823389}, {u'end': 39929, u'name': u'GL000244.1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 39929, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 39929}, {u'end': 186858, u'name': u'GL000212.1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 186858, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 186858}, {u'end': 9224644, u'name': u'HSCHR1_CTG5', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 9224644, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 9224644}, {u'end': 43691, u'name': u'GL000230.1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 43691, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 43691}, {u'end': 137718, u'name': u'GL000214.1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 137718, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 137718}, {u'end': 3519312, u'name': u'HSCHR2_CTG1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 3519312, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 3519312}, {u'end': 189789, u'name': u'GL000193.1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 189789, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 189789}, {u'end': 41934, u'name': u'GL000236.1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 41934, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 41934}, {u'end': 33824, u'name': u'GL000239.1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 33824, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 33824}, {u'end': 1936505, u'name': u'HSCHR9_CTG10', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 1936505, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 1936505}, {u'end': 464507, u'name': u'HSCHR9_CTG5', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 464507, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 464507}, {u'end': 187035, u'name': u'GL000200.1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 187035, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 187035}, {u'end': 7079216, u'name': u'HSCHR4_CTG8_1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 7079216, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 7079216}, {u'end': 9041845, u'name': u'
HSCHR4_CTG7', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 9041845, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 9041845}, {u'end': 40652, u'name': u'GL000232.1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 40652, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 40652}, {u'end': 549743, u'name': u'HSCHR9_CTG9', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 549743, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 549743}, {u'end': 868660, u'name': u'HSCHR15_CTG3', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 868660, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 868660}, {u'end': 11160936, u'name': u'HSCHR2_CTG4', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 11160936, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 11160936}, {u'end': 47100945, u'name': u'HSCHR5_CTG2', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 47100945, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 47100945}, {u'end': 172545, u'name': u'GL000215.1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 172545, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 172545}, {u'end': 42152, u'name': u'GL000241.1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 42152, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 42152}, {u'end': 813231, u'name': u'HSCHRY_CTG9', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 813231, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 813231}, {u'end': 1855370, u'name': u'HSCHR16_CTG4', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 1855370, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 1855370}, {u'end': 33963150, u'name': u'HSCHR16_CTG1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 33963150, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 33963150}, {u'end': 1229783, u'name': u'HSCHR9_CTG30', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 1229783, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 1229783}, {u'end': 26259569, u'name': u'HSCHR20_CTG1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 26259569, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 26259569}, {u'end': 115591997, u'name': u'HSCHR4_CTG12', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 115591997, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 115591997}, {u'end': 6265435, u'name': u'HSCHRY_CTG7', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 6265435, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 6265435}, {u'end': 15638046, u'name': u'HSCHR4_CTG9', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 15638046, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 15638046}, {u'end': 14783166, u'name': u'HSCHR2_CTG7_2', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 14783166, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 14783166}, {u'end': 42230487, u'name': u'HSCHR5_CTG1_1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 42230487, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 42230487}, {u'end': 39786, u'name': u'GL000248.1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 39786, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 39786}, {u'end': 36148, u'name': u'GL000201.1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 36148, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 36148}, {u'end': 39964796, u'name': u'HSCHR9_CTG1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 39964796, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 39964796}, {u'end': 45867, u'name': u'GL000237.1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 45867, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 45867}, {u'end': 25808112, u'name': u'HSCHR18_CTG2', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 25808112, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 25808112}, {u'end': 38508932, u'name': u'HSCHR11_CTG8', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 38508932, u'name': u''}], 
u'start': 1, u'isCircular': 0, u'size': 38508932}, {u'end': 7643700, u'name': u'HSCHR7_CTG4', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 7643700, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 7643700}, {u'end': 129120, u'name': u'GL000228.1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 129120, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 129120}, {u'end': 1034903, u'name': u'HSCHR12_CTG6', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 1034903, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 1034903}, {u'end': 7320557, u'name': u'HSCHR4_CTG2', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 7320557, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 7320557}, {u'end': 182896, u'name': u'GL000195.1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 182896, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 182896}, {u'end': 53620202, u'name': u'HSCHR15_CTG8', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 53620202, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 53620202}, {u'end': 369930, u'name': u'HSCHR13_CTG5', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 369930, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 369930}, {u'end': 39094935, u'name': u'HSCHR10_CTG2', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 39094935, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 39094935}, {u'end': 14866257, u'name': u'HSCHR7_CTG6', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 14866257, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 14866257}, {u'end': 27682, u'name': u'GL000210.1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 27682, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 27682}, {u'end': 50723853, u'name': u'HSCHR11_CTG1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 50723853, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 50723853}, {u'end': 1291612, u'name': u'HSCHR8_CTG5_1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 1291612, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 1291612}, {u'end': 10126369, u'name': u'HSCHR12_CTG5', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 10126369, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 10126369}, {u'end': 84213159, u'name': u'HSCHR2_CTG12', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 84213159, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 84213159}, {u'end': 92689, u'name': u'GL000208.1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 92689, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 92689}, {u'end': 554624, u'name': u'HSCHRY_CTG10_1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 554624, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 554624}, {u'end': 106433, u'name': u'GL000191.1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 106433, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 106433}, {u'end': 10102850, u'name': u'HSCHRY_CTG10_2', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 10102850, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 10102850}, {u'end': 2075804, u'name': u'HSCHR9_CTG38', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 2075804, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 2075804}, {u'end': 172149, u'name': u'GL000217.1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 172149, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 172149}, {u'end': 23002714, u'name': u'HSCHR4_CTG4', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 23002714, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 23002714}, {u'end': 33548238, u'name': u'HSCHR18_CTG1_1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 33548238, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 33548238}, {u'end': 375452, u'name': u'HSCHR9_CTG6', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 375452, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 375452}, {u'end': 1439476, u'name': u'HSCHR2_
CTG3', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 1439476, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 1439476}, {u'end': 16301654, u'name': u'HSCHR5_CTG4', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 16301654, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 16301654}, {u'end': 37175, u'name': u'GL000197.1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 37175, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 37175}, {u'end': 257719, u'name': u'HSCHR1_CTG1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 257719, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 257719}, {u'end': 997221, u'name': u'HSCHR4_CTG5', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 997221, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 997221}, {u'end': 4833398, u'name': u'HSCHR6_MHC_MCF_CTG1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 4833398, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 4833398}, {u'end': 590426, u'name': u'HSCHR4_1_CTG9', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 590426, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 590426}, {u'end': 4611984, u'name': u'HSCHR6_MHC_QBL_CTG1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 4611984, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 4611984}, {u'end': 4795371, u'name': u'HSCHR6_MHC_COX_CTG1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 4795371, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 4795371}, {u'end': 4683263, u'name': u'HSCHR6_MHC_MANN_CTG1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 4683263, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 4683263}, {u'end': 4622290, u'name': u'HSCHR6_MHC_APD_CTG1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 4622290, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 4622290}, {u'end': 1680828, u'name': u'HSCHR17_1_CTG5', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 1680828, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 1680828}, {u'end': 4610396, u'name': u'HSCHR6_MHC_DBB_CTG1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 4610396, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 4610396}, {u'end': 4928567, u'name': u'HSCHR6_MHC_SSTO_CTG1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 4928567, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 4928567}, {u'end': 16569, u'name': u'NC_012920', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 16569, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 16569}, {u'end': 41001, u'name': u'HSCHR17_RANDOM_CTG4', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 41001, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 41001}, {u'end': 81310, u'name': u'HSCHR17_RANDOM_CTG2', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 81310, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 81310}, {u'end': 38154, u'name': u'HSCHRUN_RANDOM_CTG39', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 38154, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 38154}, {u'end': 38914, u'name': u'HSCHR8_RANDOM_CTG1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 38914, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 38914}, {u'end': 186861, u'name': u'HSCHRUN_RANDOM_CTG14', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 186861, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 186861}, {u'end': 547496, u'name': u'HSCHR1_RANDOM_CTG12', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 547496, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 547496}, {u'end': 90085, u'name': u'HSCHR9_RANDOM_CTG1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 90085, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 90085}, {u'end': 19913, u'name': u'HSCHRUN_RANDOM_CTG22', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 19913, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 19913}, {u'end': 128374, u'name': u'HSCHRUN_RANDOM_CTG20', u'cytobands': 
[{u'start': 1, u'stain': u'gneg', u'end': 128374, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 128374}, {u'end': 4262, u'name': u'HSCHR18_RANDOM_CTG1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 4262, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 4262}, {u'end': 161802, u'name': u'HSCHRUN_RANDOM_CTG11', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 161802, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 161802}, {u'end': 179693, u'name': u'HSCHRUN_RANDOM_CTG16', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 179693, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 179693}, {u'end': 41933, u'name': u'HSCHRUN_RANDOM_CTG33', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 41933, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 41933}, {u'end': 39939, u'name': u'HSCHRUN_RANDOM_CTG31', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 39939, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 39939}, {u'end': 164239, u'name': u'HSCHRUN_RANDOM_CTG3', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 164239, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 164239}, {u'end': 40531, u'name': u'HSCHRUN_RANDOM_CTG27', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 40531, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 40531}, {u'end': 211173, u'name': u'HSCHRUN_RANDOM_CTG17', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 211173, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 211173}, {u'end': 36422, u'name': u'HSCHRUN_RANDOM_CTG40', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 36422, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 36422}, {u'end': 34474, u'name': u'HSCHRUN_RANDOM_CTG28', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 34474, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 34474}, {u'end': 191469, u'name': u'HSCHR4_RANDOM_CTG3', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 191469, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 191469}, {u'end': 161147, u'name': u'HSCHRUN_RANDOM_CTG9', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 161147, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 161147}, {u'end': 180455, u'name': u'HSCHRUN_RANDOM_CTG15', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 180455, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 180455}, {u'end': 27386, u'name': u'HSCHRUN_RANDOM_CTG24', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 27386, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 27386}, {u'end': 155397, u'name': u'HSCHRUN_RANDOM_CTG13', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 155397, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 155397}, {u'end': 159169, u'name': u'HSCHR19_RANDOM_CTG2', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 159169, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 159169}, {u'end': 43341, u'name': u'HSCHRUN_RANDOM_CTG36', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 43341, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 43341}, {u'end': 172294, u'name': u'HSCHRUN_RANDOM_CTG6', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 172294, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 172294}, {u'end': 169874, u'name': u'HSCHR9_RANDOM_CTG2', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 169874, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 169874}, {u'end': 38502, u'name': u'HSCHRUN_RANDOM_CTG42', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 38502, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 38502}, {u'end': 174588, u'name': u'HSCHR17_RANDOM_CTG3', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 174588, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 174588}, {u'end': 179198, u'name': u'HSCHRUN_RANDOM_CTG10', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 179198, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 179198}, {u'end': 37498, u'name': u'HSCHR17_RANDOM_CTG1', u'cytobands'
: [{u'start': 1, u'stain': u'gneg', u'end': 37498, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 37498}, {u'end': 40103, u'name': u'HSCHR11_RANDOM_CTG2', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 40103, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 40103}, {u'end': 36651, u'name': u'HSCHRUN_RANDOM_CTG38', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 36651, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 36651}, {u'end': 45941, u'name': u'HSCHRUN_RANDOM_CTG26', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 45941, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 45941}, {u'end': 15008, u'name': u'HSCHRUN_RANDOM_CTG19', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 15008, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 15008}, {u'end': 43523, u'name': u'HSCHRUN_RANDOM_CTG35', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 43523, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 43523}, {u'end': 166566, u'name': u'HSCHRUN_RANDOM_CTG1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 166566, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 166566}, {u'end': 39929, u'name': u'HSCHRUN_RANDOM_CTG37', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 39929, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 39929}, {u'end': 186858, u'name': u'HSCHRUN_RANDOM_CTG2', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 186858, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 186858}, {u'end': 43691, u'name': u'HSCHRUN_RANDOM_CTG23', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 43691, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 43691}, {u'end': 137718, u'name': u'HSCHRUN_RANDOM_CTG4', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 137718, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 137718}, {u'end': 189789, u'name': u'HSCHR4_RANDOM_CTG2', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 189789, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 189789}, {u'end': 41934, u'name': u'HSCHRUN_RANDOM_CTG29', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 41934, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 41934}, {u'end': 33824, u'name': u'HSCHRUN_RANDOM_CTG32', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 33824, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 33824}, {u'end': 187035, u'name': u'HSCHR9_RANDOM_CTG4', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 187035, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 187035}, {u'end': 40652, u'name': u'HSCHRUN_RANDOM_CTG25', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 40652, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 40652}, {u'end': 172545, u'name': u'HSCHRUN_RANDOM_CTG5', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 172545, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 172545}, {u'end': 42152, u'name': u'HSCHRUN_RANDOM_CTG34', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 42152, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 42152}, {u'end': 39786, u'name': u'HSCHRUN_RANDOM_CTG41', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 39786, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 39786}, {u'end': 36148, u'name': u'HSCHR9_RANDOM_CTG5', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 36148, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 36148}, {u'end': 45867, u'name': u'HSCHRUN_RANDOM_CTG30', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 45867, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 45867}, {u'end': 129120, u'name': u'HSCHRUN_RANDOM_CTG21', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 129120, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 129120}, {u'end': 182896, u'name': u'HSCHR7_RANDOM_CTG1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 182896, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 182896}, {u'end': 27682, u'name': u'HSCHR21_RANDOM_CTG9', u'cytobands': [{u'start': 
1, u'stain': u'gneg', u'end': 27682, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 27682}, {u'end': 92689, u'name': u'HSCHR19_RANDOM_CTG1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 92689, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 92689}, {u'end': 106433, u'name': u'HSCHR1_RANDOM_CTG5', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 106433, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 106433}, {u'end': 172149, u'name': u'HSCHRUN_RANDOM_CTG7', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 172149, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 172149}, {u'end': 37175, u'name': u'HSCHR8_RANDOM_CTG4', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 37175, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 37175}, {u'end': 119183, u'name': u'HSCHR7_1_CTG6', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 119183, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 119183}, {u'end': 182439, u'name': u'HSCHR1_1_CTG31', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 182439, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 182439}, {u'end': 309802, u'name': u'HSCHR10_1_CTG5', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 309802, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 309802}, {u'end': 385657, u'name': u'HSCHR19_1_CTG3', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 385657, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 385657}, {u'end': 63917, u'name': u'HSCHR21_1_CTG1_1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 63917, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 63917}, {u'end': 162988, u'name': u'HSCHR9_1_CTG1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 162988, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 162988}, {u'end': 110268, u'name': u'HSCHR1_2_CTG31', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 110268, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 110268}, {u'end': 179254, u'name': u'HSCHR10_1_CTG2', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 179254, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 179254}, {u'end': 71551, u'name': u'HSCHR9_1_CTG35', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 71551, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 71551}, {u'end': 184319, u'name': u'HSCHR12_1_CTG5', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 184319, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 184319}, {u'end': 96924, u'name': u'HSCHR22_1_CTG2', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 96924, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 96924}, {u'end': 89672, u'name': u'HSCHR16_2_CTG3_1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 89672, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 89672}, {u'end': 188024, u'name': u'HSCHR19_3_CTG3', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 188024, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 188024}, {u'end': 104552, u'name': u'HSCHR18_1_CTG2', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 104552, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 104552}, {u'end': 366579, u'name': u'HSCHR1_3_CTG31', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 366579, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 366579}, {u'end': 123821, u'name': u'HSCHR2_1_CTG12', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 123821, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 123821}, {u'end': 82728, u'name': u'HSCHR5_2_CTG1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 82728, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 82728}, {u'end': 101241, u'name': u'HSCHR5_1_CTG2', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 101241, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 101241}, {u'end': 180671, u'name': u'HSCHR3_1_CTG2_1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 180671, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 
180671}, {u'end': 138655, u'name': u'HSCHR12_2_CTG2_1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 138655, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 138655}, {u'end': 388773, u'name': u'HSCHR15_1_CTG8', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 388773, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 388773}, {u'end': 155864, u'name': u'HSCHR19_1_CTG3_1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 155864, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 155864}, {u'end': 74652, u'name': u'HSCHR21_3_CTG1_1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 74652, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 74652}, {u'end': 167950, u'name': u'HSCHR18_1_CTG2_1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 167950, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 167950}, {u'end': 192462, u'name': u'HSCHR16_1_CTG3_1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 192462, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 192462}, {u'end': 116690, u'name': u'HSCHR21_4_CTG1_1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 116690, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 116690}, {u'end': 164536, u'name': u'HSCHR4_1_CTG12', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 164536, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 164536}, {u'end': 124736, u'name': u'HSCHR6_1_CTG5', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 124736, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 124736}, {u'end': 60032, u'name': u'HSCHR9_3_CTG35', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 60032, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 60032}, {u'end': 159547, u'name': u'HSCHR18_2_CTG2_1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 159547, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 159547}, {u'end': 169178, u'name': u'HSCHR12_1_CTG2_1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 169178, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 169178}, {u'end': 154407, u'name': u'HSCHR11_1_CTG1_1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 154407, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 154407}, {u'end': 171286, u'name': u'HSCHR9_2_CTG35', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 171286, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 171286}, {u'end': 164789, u'name': u'HSCHR18_2_CTG1_1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 164789, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 164789}, {u'end': 376187, u'name': u'HSCHR4_1_CTG6', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 376187, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 376187}, {u'end': 173459, u'name': u'HSCHR5_1_CTG5', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 173459, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 173459}, {u'end': 120804, u'name': u'HSCHR12_1_CTG2', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 120804, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 120804}, {u'end': 143390, u'name': u'HSCHR2_1_CTG1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 143390, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 143390}, {u'end': 128385, u'name': u'HSCHR20_1_CTG1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 128385, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 128385}, {u'end': 133151, u'name': u'HSCHR17_1_CTG4', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 133151, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 133151}, {u'end': 296527, u'name': u'HSCHR15_1_CTG4', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 296527, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 296527}, {u'end': 198278, u'name': u'HSCHR18_2_CTG2', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 198278, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 198278}, {u'end': 121345, u'name': u'HSCHR4_2_CTG9', u'cytobands': [{u'start': 1, u'
stain': u'gneg', u'end': 121345, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 121345}, {u'end': 223995, u'name': u'HSCHR17_2_CTG4', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 223995, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 223995}, {u'end': 289831, u'name': u'HSCHR18_1_CTG1_1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 289831, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 289831}, {u'end': 90219, u'name': u'HSCHR17_3_CTG4', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 90219, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 90219}, {u'end': 201198, u'name': u'HSCHR21_2_CTG1_1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 201198, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 201198}, {u'end': 226852, u'name': u'HSCHR5_3_CTG1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 226852, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 226852}, {u'end': 1612928, u'name': u'HSCHR5_1_CTG1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 1612928, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 1612928}, {u'end': 167313, u'name': u'HSCHR12_1_CTG1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 167313, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 167313}, {u'end': 408271, u'name': u'HSCHR12_2_CTG2', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 408271, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 408271}, {u'end': 987716, u'name': u'HSCHR19LRC_COX1_CTG1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 987716, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 987716}, {u'end': 729519, u'name': u'HSCHR19LRC_COX2_CTG1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 729519, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 729519}, {u'end': 1064303, u'name': u'HSCHR19LRC_LRC_I_CTG1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 1064303, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 1064303}, {u'end': 1091840, u'name': u'HSCHR19LRC_LRC_J_CTG1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 1091840, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 1091840}, {u'end': 1066389, u'name': u'HSCHR19LRC_LRC_S_CTG1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 1066389, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 1066389}, {u'end': 1002682, u'name': u'HSCHR19LRC_LRC_T_CTG1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 1002682, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 1002682}, {u'end': 987100, u'name': u'HSCHR19LRC_PGF1_CTG1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 987100, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 987100}, {u'end': 796478, u'name': u'HSCHR19LRC_PGF2_CTG1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 796478, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 796478}, {u'end': 200998, u'name': u'HG142_HG150_NOVEL_TEST', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 200998, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 200998}, {u'end': 191409, u'name': u'HG151_NOVEL_TEST', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 191409, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 191409}, {u'end': 278131, u'name': u'HSCHR17_4_CTG4', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 278131, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 278131}, {u'end': 88070, u'name': u'HSCHR17_6_CTG4', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 88070, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 88070}, {u'end': 70345, u'name': u'HSCHR17_5_CTG4', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 70345, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 70345}, {u'end': 170222, u'name': u'HSCHR19_2_CTG3', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 170222, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 170222}, {u'end': 152874, u'name': u'HSCHR12_3_CTG2_1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'
end': 152874, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 152874}, {u'end': 173151, u'name': u'HSCHR3_1_CTG1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 173151, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 173151}, {u'end': 96131, u'name': u'HSCHR2_2_CTG12', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 96131, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 96131}, {u'end': 187824, u'name': u'HSCHR6_2_CTG5', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 187824, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 187824}, {u'end': 162811, u'name': u'HSCHR22_1_CTG1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 162811, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 162811}, {u'end': 74013, u'name': u'HSCHR22_2_CTG1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 74013, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 74013}, {u'end': 270261, u'name': u'HSCHR17_1_CTG1', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 270261, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 270261}], u'chromosomes': [{u'end': 180915260, u'name': u'5', u'cytobands': [{u'start': 46100001, u'stain': u'acen', u'end': 48400000, u'name': u'p11'}, {u'start': 42500001, u'stain': u'gpos50', u'end': 46100000, u'name': u'p12'}, {u'start': 38400001, u'stain': u'gneg', u'end': 42500000, u'name': u'p13.1'}, {u'start': 33800001, u'stain': u'gpos25', u'end': 38400000, u'name': u'p13.2'}, {u'start': 28900001, u'stain': u'gneg', u'end': 33800000, u'name': u'p13.3'}, {u'start': 24600001, u'stain': u'gpos100', u'end': 28900000, u'name': u'p14.1'}, {u'start': 23300001, u'stain': u'gneg', u'end': 24600000, u'name': u'p14.2'}, {u'start': 18400001, u'stain': u'gpos100', u'end': 23300000, u'name': u'p14.3'}, {u'start': 15000001, u'stain': u'gneg', u'end': 18400000, u'name': u'p15.1'}, {u'start': 9800001, u'stain': u'gpos50', u'end': 15000000, u'name': u'p15.2'}, {u'start': 6300001, u'stain': u'gneg', u'end': 9800000, u'name': u'p15.31'}, {u'start': 4500001, u'stain': u'gpos25', u'end': 6300000, u'name': u'p15.32'}, {u'start': 1, u'stain': u'gneg', u'end': 4500000, u'name': u'p15.33'}, {u'start': 48400001, u'stain': u'acen', u'end': 50700000, u'name': u'q11.1'}, {u'start': 50700001, u'stain': u'gneg', u'end': 58900000, u'name': u'q11.2'}, {u'start': 58900001, u'stain': u'gpos75', u'end': 62900000, u'name': u'q12.1'}, {u'start': 62900001, u'stain': u'gneg', u'end': 63200000, u'name': u'q12.2'}, {u'start': 63200001, u'stain': u'gpos75', u'end': 66700000, u'name': u'q12.3'}, {u'start': 66700001, u'stain': u'gneg', u'end': 68400000, u'name': u'q13.1'}, {u'start': 68400001, u'stain': u'gpos50', u'end': 73300000, u'name': u'q13.2'}, {u'start': 73300001, u'stain': u'gneg', u'end': 76900000, u'name': u'q13.3'}, {u'start': 76900001, u'stain': u'gpos50', u'end': 81400000, u'name': u'q14.1'}, {u'start': 81400001, u'stain': u'gneg', u'end': 82800000, u'name': u'q14.2'}, {u'start': 82800001, u'stain': u'gpos100', u'end': 92300000, u'name': u'q14.3'}, {u'start': 92300001, u'stain': u'gneg', u'end': 98200000, u'name': u'q15'}, {u'start': 98200001, u'stain': u'gpos100', u'end': 102800000, u'name': u'q21.1'}, {u'start': 102800001, u'stain': u'gneg', u'end': 104500000, u'name': u'q21.2'}, {u'start': 104500001, u'stain': u'gpos100', u'end': 109600000, u'name': u'q21.3'}, {u'start': 109600001, u'stain': u'gneg', u'end': 111500000, u'name': u'q22.1'}, {u'start': 111500001, u'stain': u'gpos50', u'end': 113100000, u'name': u'q22.2'}, {u'start': 113100001, u'stain': u'gneg', u'end': 115200000, u'name': u'q22.3'}, {u'start': 115200001, u'stain': u'gpos100', u'end': 121400000, u'name': u'q23.1'}, {u'start': 121400001, u'stain': u'gneg', u'end': 127300000, u'name': u'q23.2'}, {u'start': 127300001, u'stain': u'gpos100', u'end': 130600000, u'name': u'q23.3'}, {u'start': 130600001, u'stain': u'gneg', u'end': 136200000, u'name': u'q31.1'}, {u'start': 136200001, u'stain': u'gpos25', u'end': 139500000, u'name': u'q31.2'}, {u'start': 139500001, u'stain': u'gneg', u'end': 144500000,
 u'name': u'q31.3'}, {u'start': 144500001, u'stain': u'gpos75', u'end': 149800000, u'name': u'q32'}, {u'start': 149800001, u'stain': u'gneg', u'end': 152700000, u'name': u'q33.1'}, {u'start': 152700001, u'stain': u'gpos50', u'end': 155700000, u'name': u'q33.2'}, {u'start': 155700001, u'stain': u'gneg', u'end': 159900000, u'name': u'q33.3'}, {u'start': 159900001, u'stain': u'gpos100', u'end': 168500000, u'name': u'q34'}, {u'start': 168500001, u'stain': u'gneg', u'end': 172800000, u'name': u'q35.1'}, {u'start': 172800001, u'stain': u'gpos25', u'end': 176600000, u'name': u'q35.2'}, {u'start': 176600001, u'stain': u'gneg', u'end': 180915260, u'name': u'q35.3'}], u'start': 1, u'isCircular': 0, u'size': 180915260}, {u'end': 59128983, u'name': u'19', u'cytobands': [{u'start': 24400001, u'stain': u'acen', u'end': 26500000, u'name': u'p11'}, {u'start': 20000001, u'stain': u'gvar', u'end': 24400000, u'name': u'p12'}, {u'start': 16300001, u'stain': u'gneg', u'end': 20000000, u'name': u'p13.11'}, {u'start': 14000001, u'stain': u'gpos25', u'end': 16300000, u'name': u'p13.12'}, {u'start': 13900001, u'stain': u'gneg', u'end': 14000000, u'name': u'p13.13'}, {u'start': 6900001, u'stain': u'gpos25', u'end': 13900000, u'name': u'p13.2'}, {u'start': 1, u'stain': u'gneg', u'end': 6900000, u'name': u'p13.3'}, {u'start': 26500001, u'stain': u'acen', u'end': 28600000, u'name': u'q11'}, {u'start': 28600001, u'stain': u'gvar', u'end': 32400000, u'name': u'q12'}, {u'start': 32400001, u'stain': u'gneg', u'end': 35500000, u'name': u'q13.11'}, {u'start': 35500001, u'stain': u'gpos25', u'end': 38300000, u'name': u'q13.12'}, {u'start': 38300001, u'stain': u'gneg', u'end': 38700000, u'name': u'q13.13'}, {u'start': 38700001, u'stain': u'gpos25', u'end': 43400000, u'name': u'q13.2'}, {u'start': 43400001, u'stain': u'gneg', u'end': 45200000, u'name': u'q13.31'}, {u'start': 45200001, u'stain': u'gpos25', u'end': 48000000, u'name': u'q13.32'}, {u'start': 48000001, u'stain': u'gneg', u'end': 51400000, u'name': u'q13.33'}, {u'start': 51400001, u'stain': u'gpos25', u'end': 53600000, u'name': u'q13.41'}, {u'start': 53600001, u'stain': u'gneg', u'end': 56300000, u'name': u'q13.42'}, {u'start': 56300001, u'stain': u'gpos25', u'end': 59128983, u'name': u'q13.43'}], u'start': 1, u'isCircular': 0, u'size': 59128983}, {u'end': 135534747, u'name': u'10', u'cytobands': [{u'start': 38000001, u'stain': u'acen', u'end': 40200000, u'name': u'p11.1'}, {u'start': 34400001, u'stain': u'gneg', u'end': 38000000, u'name': u'p11.21'}, {u'start': 31300001, u'stain': u'gpos25', u'end': 34400000, u'name': u'p11.22'}, {u'start': 29600001, u'stain': u'gneg', u'end': 31300000, u'name': u'p11.23'}, {u'start': 24600001, u'stain': u'gpos50', u'end': 29600000, u'name': u'p12.1'}, {u'start': 22600001, u'stain': u'gneg', u'end': 24600000, u'name': u'p12.2'}, {u'start': 18700001, u'stain': u'gpos75', u'end': 22600000, u'name': u'p12.31'}, {u'start': 18600001, u'stain': u'gneg', u'end': 18700000, u'name': u'p12.32'}, {u'start': 17300001, u'stain': u'gpos75', u'end': 18600000, u'name': u'p12.33'}, {u'start': 12200001, u'stain': u'gneg', u'end': 17300000, u'name': u'p13'}, {u'start': 6600001, u'stain': u'gpos75', u'end': 12200000, u'name': u'p14'}, {u'start': 3800001, u'stain': u'gneg', u'end': 6600000, u'name': u'p15.1'}, {u'start': 3000001, u'stain': u'gpos25', u'end': 3800000, u'name': u'p15.2'}, {u'start': 1, u'stain': u'gneg', u'end': 3000000, u'name': u'p15.3'}, {u'start': 40200001, u'stain': u'acen', u'end': 42300000, u'name': u'q11.1'}, {u'start': 42300001, u'stain': u'gneg', u'end': 46100000, u'name': u'q11.21'}, {u'start': 46100001, u'stain': u'gpos25', u'end': 49900000, u'name': u'q11.22'}, {u'start': 49900001, u'stain': u'gneg', u'end': 52900000, u'name': u'q11.23'}, {u'start': 52900001, u'stain': u'gpos100', u'end': 61200000, u'name': u'q21.1'}, {u'start': 61200001, u'stain': u'gneg', u'end': 64500000, u'name': u'q21.2'}, {u'start': 64500001, u'stain': u'gpos100', u'end': 70600000, u'name': u'q21.3'}, {u'start': 70600001, u'stain': u'gneg', u'end': 74900000, u'name': u'q22.1'}, {u'
start': 74900001, u'stain': u'gpos50', u'end': 77700000, u'name': u'q22.2'}, {u'start': 77700001, u'stain': u'gneg', u'end': 82000000, u'name': u'q22.3'}, {u'start': 82000001, u'stain': u'gpos100', u'end': 87900000, u'name': u'q23.1'}, {u'start': 87900001, u'stain': u'gneg', u'end': 89500000, u'name': u'q23.2'}, {u'start': 89500001, u'stain': u'gpos75', u'end': 92900000, u'name': u'q23.31'}, {u'start': 92900001, u'stain': u'gneg', u'end': 94100000, u'name': u'q23.32'}, {u'start': 94100001, u'stain': u'gpos50', u'end': 97000000, u'name': u'q23.33'}, {u'start': 97000001, u'stain': u'gneg', u'end': 99300000, u'name': u'q24.1'}, {u'start': 99300001, u'stain': u'gpos50', u'end': 101900000, u'name': u'q24.2'}, {u'start': 101900001, u'stain': u'gneg', u'end': 103000000, u'name': u'q24.31'}, {u'start': 103000001, u'stain': u'gpos25', u'end': 104900000, u'name': u'q24.32'}, {u'start': 104900001, u'stain': u'gneg', u'end': 105800000, u'name': u'q24.33'}, {u'start': 105800001, u'stain': u'gpos100', u'end': 111900000, u'name': u'q25.1'}, {u'start': 111900001, u'stain': u'gneg', u'end': 114900000, u'name': u'q25.2'}, {u'start': 114900001, u'stain': u'gpos75', u'end': 119100000, u'name': u'q25.3'}, {u'start': 119100001, u'stain': u'gneg', u'end': 121700000, u'name': u'q26.11'}, {u'start': 121700001, u'stain': u'gpos50', u'end': 123100000, u'name': u'q26.12'}, {u'start': 123100001, u'stain': u'gneg', u'end': 127500000, u'name': u'q26.13'}, {u'start': 127500001, u'stain': u'gpos50', u'end': 130600000, u'name': u'q26.2'}, {u'start': 130600001, u'stain': u'gneg', u'end': 135534747, u'name': u'q26.3'}], u'start': 1, u'isCircular': 0, u'size': 135534747}, {u'end': 191154276, u'name': u'4', u'cytobands': [{u'start': 48200001, u'stain': u'acen', u'end': 50400000, u'name': u'p11'}, {u'start': 44600001, u'stain': u'gneg', u'end': 48200000, u'name': u'p12'}, {u'start': 41200001, u'stain': u'gpos50', u'end': 44600000, u'name': u'p13'}, {u'start': 35800001, u'stain': u'gneg', u'end': 41200000, u'name': u'p14'}, {u'start': 27700001, u'stain': u'gpos100', u'end': 35800000, u'name': u'p15.1'}, {u'start': 21300001, u'stain': u'gneg', u'end': 27700000, u'name': u'p15.2'}, {u'start': 17800001, u'stain': u'gpos75', u'end': 21300000, u'name': u'p15.31'}, {u'start': 15200001, u'stain': u'gneg', u'end': 17800000, u'name': u'p15.32'}, {u'start': 11300001, u'stain': u'gpos50', u'end': 15200000, u'name': u'p15.33'}, {u'start': 6000001, u'stain': u'gneg', u'end': 11300000, u'name': u'p16.1'}, {u'start': 4500001, u'stain': u'gpos25', u'end': 6000000, u'name': u'p16.2'}, {u'start': 1, u'stain': u'gneg', u'end': 4500000, u'name': u'p16.3'}, {u'start': 50400001, u'stain': u'acen', u'end': 52700000, u'name': u'q11'}, {u'start': 52700001, u'stain': u'gneg', u'end': 59500000, u'name': u'q12'}, {u'start': 59500001, u'stain': u'gpos100', u'end': 66600000, u'name': u'q13.1'}, {u'start': 66600001, u'stain': u'gneg', u'end': 70500000, u'name': u'q13.2'}, {u'start': 70500001, u'stain': u'gpos75', u'end': 76300000, u'name': u'q13.3'}, {u'start': 76300001, u'stain': u'gneg', u'end': 78900000, u'name': u'q21.1'}, {u'start': 78900001, u'stain': u'gpos50', u'end': 82400000, u'name': u'q21.21'}, {u'start': 82400001, u'stain': u'gneg', u'end': 84100000, u'name': u'q21.22'}, {u'start': 84100001, u'stain': u'gpos25', u'end': 86900000, u'name': u'q21.23'}, {u'start': 86900001, u'stain': u'gneg', u'end': 88000000, u'name': u'q21.3'}, {u'start': 88000001, u'stain': u'gpos75', u'end': 93700000, u'name': u'q22.1'}, {u'start': 93700001, u'stain': u'gneg', u'end': 95100000, u'name': u'q22.2'}, {u'start': 95100001, u'stain': u'gpos75', u'end': 98800000, u'name': u'q22.3'}, {u'start': 98800001, u'stain': u'gneg', u'end': 101100000, u'name': u'q23'}, {u'start': 101100001, u'stain': u'gpos50', u'end': 107700000, u'name': u'q24'}, {u'start': 107700001, u'stain': u'gneg', u'end': 114100000, u'name': u'q25'}, {u'start': 114100001, u'stain': u'gpos75', u'end': 120800000, u'name': u'q26'}, {u'start': 120800001, u'stain': u'gneg', u'end': 123800000, u'name': u'q27'}, {u'start': 123800001, u'stain': 
u'gpos50', u'end': 128800000, u'name': u'q28.1'}, {u'start': 128800001, u'stain': u'gneg', u'end': 131100000, u'name': u'q28.2'}, {u'start': 131100001, u'stain': u'gpos100', u'end': 139500000, u'name': u'q28.3'}, {u'start': 139500001, u'stain': u'gneg', u'end': 141500000, u'name': u'q31.1'}, {u'start': 141500001, u'stain': u'gpos25', u'end': 146800000, u'name': u'q31.21'}, {u'start': 146800001, u'stain': u'gneg', u'end': 148500000, u'name': u'q31.22'}, {u'start': 148500001, u'stain': u'gpos25', u'end': 151100000, u'name': u'q31.23'}, {u'start': 151100001, u'stain': u'gneg', u'end': 155600000, u'name': u'q31.3'}, {u'start': 155600001, u'stain': u'gpos100', u'end': 161800000, u'name': u'q32.1'}, {u'start': 161800001, u'stain': u'gneg', u'end': 164500000, u'name': u'q32.2'}, {u'start': 164500001, u'stain': u'gpos100', u'end': 170100000, u'name': u'q32.3'}, {u'start': 170100001, u'stain': u'gneg', u'end': 171900000, u'name': u'q33'}, {u'start': 171900001, u'stain': u'gpos75', u'end': 176300000, u'name': u'q34.1'}, {u'start': 176300001, u'stain': u'gneg', u'end': 177500000, u'name': u'q34.2'}, {u'start': 177500001, u'stain': u'gpos100', u'end': 183200000, u'name': u'q34.3'}, {u'start': 183200001, u'stain': u'gneg', u'end': 187100000, u'name': u'q35.1'}, {u'start': 187100001, u'stain': u'gpos25', u'end': 191154276, u'name': u'q35.2'}], u'start': 1, u'isCircular': 0, u'size': 191154276}, {u'end': 146364022, u'name': u'8', u'cytobands': [{u'start': 43100001, u'stain': u'acen', u'end': 45600000, u'name': u'p11.1'}, {u'start': 39700001, u'stain': u'gneg', u'end': 43100000, u'name': u'p11.21'}, {u'start': 38300001, u'stain': u'gpos25', u'end': 39700000, u'name': u'p11.22'}, {u'start': 36500001, u'stain': u'gneg', u'end': 38300000, u'name': u'p11.23'}, {u'start': 28800001, u'stain': u'gpos75', u'end': 36500000, u'name': u'p12'}, {u'start': 27400001, u'stain': u'gneg', u'end': 28800000, u'name': u'p21.1'}, {u'start': 23300001, u'stain': u'gpos50', u'end': 27400000, u'name': u'p21.2'}, {u'start': 19000001, u'stain': u'gneg', u'end': 23300000, u'name': u'p21.3'}, {u'start': 12700001, u'stain': u'gpos100', u'end': 19000000, u'name': u'p22'}, {u'start': 6200001, u'stain': u'gneg', u'end': 12700000, u'name': u'p23.1'}, {u'start': 2200001, u'stain': u'gpos75', u'end': 6200000, u'name': u'p23.2'}, {u'start': 1, u'stain': u'gneg', u'end': 2200000, u'name': u'p23.3'}, {u'start': 45600001, u'stain': u'acen', u'end': 48100000, u'name': u'q11.1'}, {u'start': 48100001, u'stain': u'gneg', u'end': 52200000, u'name': u'q11.21'}, {u'start': 52200001, u'stain': u'gpos75', u'end': 52600000, u'name': u'q11.22'}, {u'start': 52600001, u'stain': u'gneg', u'end': 55500000, u'name': u'q11.23'}, {u'start': 55500001, u'stain': u'gpos50', u'end': 61600000, u'name': u'q12.1'}, {u'start': 61600001, u'stain': u'gneg', u'end': 62200000, u'name': u'q12.2'}, {u'start': 62200001, u'stain': u'gpos50', u'end': 66000000, u'name': u'q12.3'}, {u'start': 66000001, u'stain': u'gneg', u'end': 68000000, u'name': u'q13.1'}, {u'start': 68000001, u'stain': u'gpos50', u'end': 70500000, u'name': u'q13.2'}, {u'start': 70500001, u'stain': u'gneg', u'end': 73900000, u'name': u'q13.3'}, {u'start': 73900001, u'stain': u'gpos100', u'end': 78300000, u'name': u'q21.11'}, {u'start': 78300001, u'stain': u'gneg', u'end': 80100000, u'name': u'q21.12'}, {u'start': 80100001, u'stain': u'gpos75', u'end': 84600000, u'name': u'q21.13'}, {u'start': 84600001, u'stain': u'gneg', u'end': 86900000, u'name': u'q21.2'}, {u'start': 86900001, u'stain': u'gpos100', u'end': 93300000, u'name': u'q21.3'}, {u'start': 93300001, u'stain': u'gneg', u'end': 99000000, u'name': u'q22.1'}, {u'start': 99000001, u'stain': u'gpos25', u'end': 101600000, u'name': u'q22.2'}, {u'start': 101600001, u'stain': u'gneg', u'end': 106200000, u'name': u'q22.3'}, {u'start': 106200001, u'stain': u'gpos75', u'end': 110500000, u'name': u'q23.1'}, {u'start': 110500001, u'stain': u'gneg', u'end': 112100000, u'name': u'q23.2'}, {u'start': 112100001, u'stain': u'gpos100', u'end': 117700000, u'name': u'q23.3'}, {u'start': 117700001, u'stain':
 u'gneg', u'end': 119200000, u'name': u'q24.11'}, {u'start': 119200001, u'stain': u'gpos50', u'end': 122500000, u'name': u'q24.12'}, {u'start': 122500001, u'stain': u'gneg', u'end': 127300000, u'name': u'q24.13'}, {u'start': 127300001, u'stain': u'gpos50', u'end': 131500000, u'name': u'q24.21'}, {u'start': 131500001, u'stain': u'gneg', u'end': 136400000, u'name': u'q24.22'}, {u'start': 136400001, u'stain': u'gpos75', u'end': 139900000, u'name': u'q24.23'}, {u'start': 139900001, u'stain': u'gneg', u'end': 146364022, u'name': u'q24.3'}], u'start': 1, u'isCircular': 0, u'size': 146364022}, {u'end': 63025520, u'name': u'20', u'cytobands': [{u'start': 25600001, u'stain': u'acen', u'end': 27500000, u'name': u'p11.1'}, {u'start': 22300001, u'stain': u'gneg', u'end': 25600000, u'name': u'p11.21'}, {u'start': 21300001, u'stain': u'gpos25', u'end': 22300000, u'name': u'p11.22'}, {u'start': 17900001, u'stain': u'gneg', u'end': 21300000, u'name': u'p11.23'}, {u'start': 12100001, u'stain': u'gpos75', u'end': 17900000, u'name': u'p12.1'}, {u'start': 9200001, u'stain': u'gneg', u'end': 12100000, u'name': u'p12.2'}, {u'start': 5100001, u'stain': u'gpos75', u'end': 9200000, u'name': u'p12.3'}, {u'start': 1, u'stain': u'gneg', u'end': 5100000, u'name': u'p13'}, {u'start': 27500001, u'stain': u'acen', u'end': 29400000, u'name': u'q11.1'}, {u'start': 29400001, u'stain': u'gneg', u'end': 32100000, u'name': u'q11.21'}, {u'start': 32100001, u'stain': u'gpos25', u'end': 34400000, u'name': u'q11.22'}, {u'start': 34400001, u'stain': u'gneg', u'end': 37600000, u'name': u'q11.23'}, {u'start': 37600001, u'stain': u'gpos75', u'end': 41700000, u'name': u'q12'}, {u'start': 41700001, u'stain': u'gneg', u'end': 42100000, u'name': u'q13.11'}, {u'start': 42100001, u'stain': u'gpos25', u'end': 46400000, u'name': u'q13.12'}, {u'start': 46400001, u'stain': u'gneg', u'end': 49800000, u'name': u'q13.13'}, {u'start': 49800001, u'stain': u'gpos75', u'end': 55000000, u'name': u'q13.2'}, {u'start': 55000001, u'stain': u'gneg', u'end': 56500000, u'name': u'q13.31'}, {u'start': 56500001, u'stain': u'gpos50', u'end': 58400000, u'name': u'q13.32'}, {u'start': 58400001, u'stain': u'gneg', u'end': 63025520, u'name': u'q13.33'}], u'start': 1, u'isCircular': 0, u'size': 63025520}, {u'end': 102531392, u'name': u'15', u'cytobands': [{u'start': 15800001, u'stain': u'acen', u'end': 19000000, u'name': u'p11.1'}, {u'start': 8700001, u'stain': u'gvar', u'end': 15800000, u'name': u'p11.2'}, {u'start': 3900001, u'stain': u'stalk', u'end': 8700000, u'name': u'p12'}, {u'start': 1, u'stain': u'gvar', u'end': 3900000, u'name': u'p13'}, {u'start': 19000001, u'stain': u'acen', u'end': 20700000, u'name': u'q11.1'}, {u'start': 20700001, u'stain': u'gneg', u'end': 25700000, u'name': u'q11.2'}, {u'start': 25700001, u'stain': u'gpos50', u'end': 28100000, u'name': u'q12'}, {u'start': 28100001, u'stain': u'gneg', u'end': 30300000, u'name': u'q13.1'}, {u'start': 30300001, u'stain': u'gpos50', u'end': 31200000, u'name': u'q13.2'}, {u'start': 31200001, u'stain': u'gneg', u'end': 33600000, u'name': u'q13.3'}, {u'start': 33600001, u'stain': u'gpos75', u'end': 40100000, u'name': u'q14'}, {u'start': 40100001, u'stain': u'gneg', u'end': 42800000, u'name': u'q15.1'}, {u'start': 42800001, u'stain': u'gpos25', u'end': 43600000, u'name': u'q15.2'}, {u'start': 43600001, u'stain': u'gneg', u'end': 44800000, u'name': u'q15.3'}, {u'start': 44800001, u'stain': u'gpos75', u'end': 49500000, u'name': u'q21.1'}, {u'start': 49500001, u'stain': u'gneg', u'end': 52900000, u'name': u'q21.2'}, {u'start': 52900001, u'stain': u'gpos75', u'end': 59100000, u'name': u'q21.3'}, {u'start': 59100001, u'stain': u'gneg', u'end': 59300000, u'name': u'q22.1'}, {u'start': 59300001, u'stain': u'gpos25', u'end': 63700000, u'name': u'q22.2'}, {u'start': 63700001, u'stain': u'gneg', u'end': 67200000, u'name': u'q22.31'}, {u'start': 67200001, u'stain': u'gpos25', u'end': 67300000, u'name': u'q22.32'}, {u'start': 67300001, u'stain': u'gneg', u'end': 67500000, u'name': u'q22.33'}, {u'start': 67500001, u'stain': u'gpos25', u'end': 72700000,
 u'name': u'q23'}, {u'start': 72700001, u'stain': u'gneg', u'end': 75200000, u'name': u'q24.1'}, {u'start': 75200001, u'stain': u'gpos25', u'end': 76600000, u'name': u'q24.2'}, {u'start': 76600001, u'stain': u'gneg', u'end': 78300000, u'name': u'q24.3'}, {u'start': 78300001, u'stain': u'gpos50', u'end': 81700000, u'name': u'q25.1'}, {u'start': 81700001, u'stain': u'gneg', u'end': 85200000, u'name': u'q25.2'}, {u'start': 85200001, u'stain': u'gpos50', u'end': 89100000, u'name': u'q25.3'}, {u'start': 89100001, u'stain': u'gneg', u'end': 94300000, u'name': u'q26.1'}, {u'start': 94300001, u'stain': u'gpos50', u'end': 98500000, u'name': u'q26.2'}, {u'start': 98500001, u'stain': u'gneg', u'end': 102531392, u'name': u'q26.3'}], u'start': 1, u'isCircular': 0, u'size': 102531392}, {u'end': 107349540, u'name': u'14', u'cytobands': [{u'start': 16100001, u'stain': u'acen', u'end': 17600000, u'name': u'p11.1'}, {u'start': 8100001, u'stain': u'gvar', u'end': 16100000, u'name': u'p11.2'}, {u'start': 3700001, u'stain': u'stalk', u'end': 8100000, u'name': u'p12'}, {u'start': 1, u'stain': u'gvar', u'end': 3700000, u'name': u'p13'}, {u'start': 17600001, u'stain': u'acen', u'end': 19100000, u'name': u'q11.1'}, {u'start': 19100001, u'stain': u'gneg', u'end': 24600000, u'name': u'q11.2'}, {u'start': 24600001, u'stain': u'gpos100', u'end': 33300000, u'name': u'q12'}, {u'start': 33300001, u'stain': u'gneg', u'end': 35300000, u'name': u'q13.1'}, {u'start': 35300001, u'stain': u'gpos50', u'end': 36600000, u'name': u'q13.2'}, {u'start': 36600001, u'stain': u'gneg', u'end': 37800000, u'name': u'q13.3'}, {u'start': 37800001, u'stain': u'gpos100', u'end': 43500000, u'name': u'q21.1'}, {u'start': 43500001, u'stain': u'gneg', u'end': 47200000, u'name': u'q21.2'}, {u'start': 47200001, u'stain': u'gpos100', u'end': 50900000, u'name': u'q21.3'}, {u'start': 50900001, u'stain': u'gneg', u'end': 54100000, u'name': u'q22.1'}, {u'start': 54100001, u'stain': u'gpos25', u'end': 55500000, u'name': u'q22.2'}, {u'start': 55500001, u'stain': u'gneg', u'end': 58100000, u'name': u'q22.3'}, {u'start': 58100001, u'stain': u'gpos75', u'end': 62100000, u'name': u'q23.1'}, {u'start': 62100001, u'stain': u'gneg', u'end': 64800000, u'name': u'q23.2'}, {u'start': 64800001, u'stain': u'gpos50', u'end': 67900000, u'name': u'q23.3'}, {u'start': 67900001, u'stain': u'gneg', u'end': 70200000, u'name': u'q24.1'}, {u'start': 70200001, u'stain': u'gpos50', u'end': 73800000, u'name': u'q24.2'}, {u'start': 73800001, u'stain': u'gneg', u'end': 79300000, u'name': u'q24.3'}, {u'start': 79300001, u'stain': u'gpos100', u'end': 83600000, u'name': u'q31.1'}, {u'start': 83600001, u'stain': u'gneg', u'end': 84900000, u'name': u'q31.2'}, {u'start': 84900001, u'stain': u'gpos100', u'end': 89800000, u'name': u'q31.3'}, {u'start': 89800001, u'stain': u'gneg', u'end': 91900000, u'name': u'q32.11'}, {u'start': 91900001, u'stain': u'gpos25', u'end': 94700000, u'name': u'q32.12'}, {u'start': 94700001, u'stain': u'gneg', u'end': 96300000, u'name': u'q32.13'}, {u'start': 96300001, u'stain': u'gpos50', u'end': 101400000, u'name': u'q32.2'}, {u'start': 101400001, u'stain': u'gneg', u'end': 103200000, u'name': u'q32.31'}, {u'start': 103200001, u'stain': u'gpos50', u'end': 104000000, u'name': u'q32.32'}, {u'start': 104000001, u'stain': u'gneg', u'end': 107349540, u'name': u'q32.33'}], u'start': 1, u'isCircular': 0, u'size': 107349540}, {u'end': 133851895, u'name': u'12', u'cytobands': [{u'start': 33300001, u'stain': u'acen', u'end': 35800000, u'name': u'p11.1'}, {u'start': 30700001, u'stain': u'gneg', u'end': 33300000, u'name': u'p11.21'}, {u'start': 27800001, u'stain': u'gpos50', u'end': 30700000, u'name': u'p11.22'}, {u'start': 26500001, u'stain': u'gneg', u'end': 27800000, u'name': u'p11.23'}, {u'start': 21300001, u'stain': u'gpos100', u'end': 26500000, u'name': u'p12.1'}, {u'start': 20000001, u'stain': u'gneg', u'end': 21300000, u'name': u'p12.2'}, {u'start': 14800001, u'stain': u'gpos100', u'end': 20000000, u'name': u'p12.3'}, {u'start': 12800001, u'stain': u'gneg', u'end': 14800000, u'name': u'p13.1'},
 {u'start': 10100001, u'stain': u'gpos75', u'end': 12800000, u'name': u'p13.2'}, {u'start': 5400001, u'stain': u'gneg', u'end': 10100000, u'name': u'p13.31'}, {u'start': 3300001, u'stain': u'gpos25', u'end': 5400000, u'name': u'p13.32'}, {u'start': 1, u'stain': u'gneg', u'end': 3300000, u'name': u'p13.33'}, {u'start': 35800001, u'stain': u'acen', u'end': 38200000, u'name': u'q11'}, {u'start': 38200001, u'stain': u'gpos100', u'end': 46400000, u'name': u'q12'}, {u'start': 46400001, u'stain': u'gneg', u'end': 49100000, u'name': u'q13.11'}, {u'start': 49100001, u'stain': u'gpos25', u'end': 51500000, u'name': u'q13.12'}, {u'start': 51500001, u'stain': u'gneg', u'end': 54900000, u'name': u'q13.13'}, {u'start': 54900001, u'stain': u'gpos25', u'end': 56600000, u'name': u'q13.2'}, {u'start': 56600001, u'stain': u'gneg', u'end': 58100000, u'name': u'q13.3'}, {u'start': 58100001, u'stain': u'gpos75', u'end': 63100000, u'name': u'q14.1'}, {u'start': 63100001, u'stain': u'gneg', u'end': 65100000, u'name': u'q14.2'}, {u'start': 65100001, u'stain': u'gpos50', u'end': 67700000, u'name': u'q14.3'}, {u'start': 67700001, u'stain': u'gneg', u'end': 71500000, u'name': u'q15'}, {u'start': 71500001, u'stain': u'gpos75', u'end': 75700000, u'name': u'q21.1'}, {u'start': 75700001, u'stain': u'gneg', u'end': 80300000, u'name': u'q21.2'}, {u'start': 80300001, u'stain': u'gpos100', u'end': 86700000, u'name': u'q21.31'}, {u'start': 86700001, u'stain': u'gneg', u'end': 89000000, u'name': u'q21.32'}, {u'start': 89000001, u'stain': u'gpos100', u'end': 92600000, u'name': u'q21.33'}, {u'start': 92600001, u'stain': u'gneg', u'end': 96200000, u'name': u'q22'}, {u'start': 96200001, u'stain': u'gpos75', u'end': 101600000, u'name': u'q23.1'}, {u'start': 101600001, u'stain': u'gneg', u'end': 103800000, u'name': u'q23.2'}, {u'start': 103800001, u'stain': u'gpos50', u'end': 109000000, u'name': u'q23.3'}, {u'start': 109000001, u'stain': u'gneg', u'end': 111700000, u'name': u'q24.11'}, {u'start': 111700001, u'stain': u'gpos25', u'end': 112300000, u'name': u'q24.12'}, {u'start': 112300001, u'stain': u'gneg', u'end': 114300000, u'name': u'q24.13'}, {u'start': 114300001, u'stain': u'gpos50', u'end': 116800000, u'name': u'q24.21'}, {u'start': 116800001, u'stain': u'gneg', u'end': 118100000, u'name': u'q24.22'}, {u'start': 118100001, u'stain': u'gpos50', u'end': 120700000, u'name': u'q24.23'}, {u'start': 120700001, u'stain': u'gneg', u'end': 125900000, u'name': u'q24.31'}, {u'start': 125900001, u'stain': u'gpos50', u'end': 129300000, u'name': u'q24.32'}, {u'start': 129300001, u'stain': u'gneg', u'end': 133851895, u'name': u'q24.33'}], u'start': 1, u'isCircular': 0, u'size': 133851895}, {u'end': 141213431, u'name': u'9', u'cytobands': [{u'start': 47300001, u'stain': u'acen', u'end': 49000000, u'name': u'p11.1'}, {u'start': 43600001, u'stain': u'gneg', u'end': 47300000, u'name': u'p11.2'}, {u'start': 41000001, u'stain': u'gpos50', u'end': 43600000, u'name': u'p12'}, {u'start': 38400001, u'stain': u'gneg', u'end': 41000000, u'name': u'p13.1'}, {u'start': 36300001, u'stain': u'gpos25', u'end': 38400000, u'name': u'p13.2'}, {u'start': 33200001, u'stain': u'gneg', u'end': 36300000, u'name': u'p13.3'}, {u'start': 28000001, u'stain': u'gpos100', u'end': 33200000, u'name': u'p21.1'}, {u'start': 25600001, u'stain': u'gneg', u'end': 28000000, u'name': u'p21.2'}, {u'start': 19900001, u'stain': u'gpos100', u'end': 25600000, u'name': u'p21.3'}, {u'start': 18500001, u'stain': u'gneg', u'end': 19900000, u'name': u'p22.1'}, {u'start': 16600001, u'stain': u'gpos25', u'end': 18500000, u'name': u'p22.2'}, {u'start': 14200001, u'stain': u'gneg', u'end': 16600000, u'name': u'p22.3'}, {u'start': 9000001, u'stain': u'gpos75', u'end': 14200000, u'name': u'p23'}, {u'start': 4600001, u'stain': u'gneg', u'end': 9000000, u'name': u'p24.1'}, {u'start': 2200001, u'stain': u'gpos25', u'end': 4600000, u'name': u'p24.2'}, {u'start': 1, u'stain': u'gneg', u'end': 2200000, u'name': u'p24.3'}, {u'start': 49000001, u'stain': u'acen', u'end': 50700000, u'name': u'q11'}, {u'start': 50700001, u'stain': u'gvar'
, u'end': 65900000, u'name': u'q12'}, {u'start': 65900001, u'stain': u'gneg', u'end': 68700000, u'name': u'q13'}, {u'start': 68700001, u'stain': u'gpos25', u'end': 72200000, u'name': u'q21.11'}, {u'start': 72200001, u'stain': u'gneg', u'end': 74000000, u'name': u'q21.12'}, {u'start': 74000001, u'stain': u'gpos50', u'end': 79200000, u'name': u'q21.13'}, {u'start': 79200001, u'stain': u'gneg', u'end': 81100000, u'name': u'q21.2'}, {u'start': 81100001, u'stain': u'gpos50', u'end': 84100000, u'name': u'q21.31'}, {u'start': 84100001, u'stain': u'gneg', u'end': 86900000, u'name': u'q21.32'}, {u'start': 86900001, u'stain': u'gpos50', u'end': 90400000, u'name': u'q21.33'}, {u'start': 90400001, u'stain': u'gneg', u'end': 91800000, u'name': u'q22.1'}, {u'start': 91800001, u'stain': u'gpos25', u'end': 93900000, u'name': u'q22.2'}, {u'start': 93900001, u'stain': u'gneg', u'end': 96600000, u'name': u'q22.31'}, {u'start': 96600001, u'stain': u'gpos25', u'end': 99300000, u'name': u'q22.32'}, {u'start': 99300001, u'stain': u'gneg', u'end': 102600000, u'name': u'q22.33'}, {u'start': 102600001, u'stain': u'gpos100', u'end': 108200000, u'name': u'q31.1'}, {u'start': 108200001, u'stain': u'gneg', u'end': 111300000, u'name': u'q31.2'}, {u'start': 111300001, u'stain': u'gpos25', u'end': 114900000, u'name': u'q31.3'}, {u'start': 114900001, u'stain': u'gneg', u'end': 117700000, u'name': u'q32'}, {u'start': 117700001, u'stain': u'gpos75', u'end': 122500000, u'name': u'q33.1'}, {u'start': 122500001, u'stain': u'gneg', u'end': 125800000, u'name': u'q33.2'}, {u'start': 125800001, u'stain': u'gpos25', u'end': 130300000, u'name': u'q33.3'}, {u'start': 130300001, u'stain': u'gneg', u'end': 133500000, u'name': u'q34.11'}, {u'start': 133500001, u'stain': u'gpos25', u'end': 134000000, u'name': u'q34.12'}, {u'start': 134000001, u'stain': u'gneg', u'end': 135900000, u'name': u'q34.13'}, {u'start': 135900001, u'stain': u'gpos25', u'end': 137400000, u'name': u'q34.2'}, {u'start': 137400001, u'stain': u'gneg', u'end': 141213431, u'name': u'q34.3'}], u'start': 1, u'isCircular': 0, u'size': 141213431}, {u'end': 198022430, u'name': u'3', u'cytobands': [{u'start': 87900001, u'stain': u'acen', u'end': 91000000, u'name': u'p11.1'}, {u'start': 87200001, u'stain': u'gneg', u'end': 87900000, u'name': u'p11.2'}, {u'start': 83500001, u'stain': u'gpos75', u'end': 87200000, u'name': u'p12.1'}, {u'start': 79800001, u'stain': u'gneg', u'end': 83500000, u'name': u'p12.2'}, {u'start': 74200001, u'stain': u'gpos75', u'end': 79800000, u'name': u'p12.3'}, {u'start': 69800001, u'stain': u'gneg', u'end': 74200000, u'name': u'p13'}, {u'start': 63700001, u'stain': u'gpos50', u'end': 69800000, u'name': u'p14.1'}, {u'start': 58600001, u'stain': u'gneg', u'end': 63700000, u'name': u'p14.2'}, {u'start': 54400001, u'stain': u'gpos50', u'end': 58600000, u'name': u'p14.3'}, {u'start': 52300001, u'stain': u'gneg', u'end': 54400000, u'name': u'p21.1'}, {u'start': 50600001, u'stain': u'gpos25', u'end': 52300000, u'name': u'p21.2'}, {u'start': 44200001, u'stain': u'gneg', u'end': 50600000, u'name': u'p21.31'}, {u'start': 44100001, u'stain': u'gpos50', u'end': 44200000, u'name': u'p21.32'}, {u'start': 43700001, u'stain': u'gneg', u'end': 44100000, u'name': u'p21.33'}, {u'start': 39400001, u'stain': u'gpos75', u'end': 43700000, u'name': u'p22.1'}, {u'start': 36500001, u'stain': u'gneg', u'end': 39400000, u'name': u'p22.2'}, {u'start': 32100001, u'stain': u'gpos50', u'end': 36500000, u'name': u'p22.3'}, {u'start': 30900001, u'stain': u'gneg', u'end': 32100000, u'name': u'p23'}, {u'start': 26400001, u'stain': u'gpos75', u'end': 30900000, u'name': u'p24.1'}, {u'start': 23900001, u'stain': u'gneg', u'end': 26400000, u'name': u'p24.2'}, {u'start': 16400001, u'stain': u'gpos100', u'end': 23900000, u'name': u'p24.3'}, {u'start': 13300001, u'stain': u'gneg', u'end': 16400000, u'name': u'p25.1'}, {u'start': 11800001, u'stain': u'gpos25', u'end': 13300000, u'name': u'p25.2'}, {u'start': 8700001, u'stain': u'gneg', u'end': 11800000, u'name': u'p25.3'}, {u'start': 4000001, u'stain': u'gpos50', u'end': 
8700000, u'name': u'p26.1'}, {u'start': 2800001, u'stain': u'gneg', u'end': 4000000, u'name': u'p26.2'}, {u'start': 1, u'stain': u'gpos50', u'end': 2800000, u'name': u'p26.3'}, {u'start': 91000001, u'stain': u'acen', u'end': 93900000, u'name': u'q11.1'}, {u'start': 93900001, u'stain': u'gvar', u'end': 98300000, u'name': u'q11.2'}, {u'start': 98300001, u'stain': u'gneg', u'end': 100000000, u'name': u'q12.1'}, {u'start': 100000001, u'stain': u'gpos25', u'end': 100900000, u'name': u'q12.2'}, {u'start': 100900001, u'stain': u'gneg', u'end': 102800000, u'name': u'q12.3'}, {u'start': 102800001, u'stain': u'gpos75', u'end': 106200000, u'name': u'q13.11'}, {u'start': 106200001, u'stain': u'gneg', u'end': 107900000, u'name': u'q13.12'}, {u'start': 107900001, u'stain': u'gpos50', u'end': 111300000, u'name': u'q13.13'}, {u'start': 111300001, u'stain': u'gneg', u'end': 113500000, u'name': u'q13.2'}, {u'start': 113500001, u'stain': u'gpos75', u'end': 117300000, u'name': u'q13.31'}, {u'start': 117300001, u'stain': u'gneg', u'end': 119000000, u'name': u'q13.32'}, {u'start': 119000001, u'stain': u'gpos75', u'end': 121900000, u'name': u'q13.33'}, {u'start': 121900001, u'stain': u'gneg', u'end': 123800000, u'name': u'q21.1'}, {u'start': 123800001, u'stain': u'gpos25', u'end': 125800000, u'name': u'q21.2'}, {u'start': 125800001, u'stain': u'gneg', u'end': 129200000, u'name': u'q21.3'}, {u'start': 129200001, u'stain': u'gpos25', u'end': 133700000, u'name': u'q22.1'}, {u'start': 133700001, u'stain': u'gneg', u'end': 135700000, u'name': u'q22.2'}, {u'start': 135700001, u'stain': u'gpos25', u'end': 138700000, u'name': u'q22.3'}, {u'start': 138700001, u'stain': u'gneg', u'end': 142800000, u'name': u'q23'}, {u'start': 142800001, u'stain': u'gpos100', u'end': 148900000, u'name': u'q24'}, {u'start': 148900001, u'stain': u'gneg', u'end': 152100000, u'name': u'q25.1'}, {u'start': 152100001, u'stain': u'gpos50', u'end': 155000000, u'name': u'q25.2'}, {u'start': 155000001, u'stain': u'gneg', u'end': 157000000, u'name': u'q25.31'}, {u'start': 157000001, u'stain': u'gpos50', u'end': 159000000, u'name': u'q25.32'}, {u'start': 159000001, u'stain': u'gneg', u'end': 160700000, u'name': u'q25.33'}, {u'start': 160700001, u'stain': u'gpos100', u'end': 167600000, u'name': u'q26.1'}, {u'start': 167600001, u'stain': u'gneg', u'end': 170900000, u'name': u'q26.2'}, {u'start': 170900001, u'stain': u'gpos75', u'end': 175700000, u'name': u'q26.31'}, {u'start': 175700001, u'stain': u'gneg', u'end': 179000000, u'name': u'q26.32'}, {u'start': 179000001, u'stain': u'gpos75', u'end': 182700000, u'name': u'q26.33'}, {u'start': 182700001, u'stain': u'gneg', u'end': 184500000, u'name': u'q27.1'}, {u'start': 184500001, u'stain': u'gpos25', u'end': 186000000, u'name': u'q27.2'}, {u'start': 186000001, u'stain': u'gneg', u'end': 187900000, u'name': u'q27.3'}, {u'start': 187900001, u'stain': u'gpos75', u'end': 192300000, u'name': u'q28'}, {u'start': 192300001, u'stain': u'gneg', u'end': 198022430, u'name': u'q29'}], u'start': 1, u'isCircular': 0, u'size': 198022430}, {u'end': 155270560, u'name': u'X', u'cytobands': [{u'start': 58100001, u'stain': u'acen', u'end': 60600000, u'name': u'p11.1'}, {u'start': 54800001, u'stain': u'gneg', u'end': 58100000, u'name': u'p11.21'}, {u'start': 49800001, u'stain': u'gpos25', u'end': 54800000, u'name': u'p11.22'}, {u'start': 46400001, u'stain': u'gneg', u'end': 49800000, u'name': u'p11.23'}, {u'start': 42400001, u'stain': u'gpos75', u'end': 46400000, u'name': u'p11.3'}, {u'start': 37600001, u'stain': u'gneg', u'end': 42400000, u'name': u'p11.4'}, {u'start': 31500001, u'stain': u'gpos100', u'end': 37600000, u'name': u'p21.1'}, {u'start': 29300001, u'stain': u'gneg', u'end': 31500000, u'name': u'p21.2'}, {u'start': 24900001, u'stain': u'gpos100', u'end': 29300000, u'name': u'p21.3'}, {u'start': 21900001, u'stain': u'gneg', u'end': 24900000, u'name': u'p22.11'}, {u'start': 19300001, u'stain': u'gpos50', u'end': 21900000, u'name': u'p22.12'}, {u'start': 17100001, u'stain': u'gneg', u'end': 19300000, u'name': u'p22.13'}, {u'start': 9500001, u'stain':
 u'gpos50', u'end': 17100000, u'name': u'p22.2'}, {u'start': 6000001, u'stain': u'gneg', u'end': 9500000, u'name': u'p22.31'}, {u'start': 4300001, u'stain': u'gpos50', u'end': 6000000, u'name': u'p22.32'}, {u'start': 1, u'stain': u'gneg', u'end': 4300000, u'name': u'p22.33'}, {u'start': 60600001, u'stain': u'acen', u'end': 63000000, u'name': u'q11.1'}, {u'start': 63000001, u'stain': u'gneg', u'end': 64600000, u'name': u'q11.2'}, {u'start': 64600001, u'stain': u'gpos50', u'end': 67800000, u'name': u'q12'}, {u'start': 67800001, u'stain': u'gneg', u'end': 71800000, u'name': u'q13.1'}, {u'start': 71800001, u'stain': u'gpos50', u'end': 73900000, u'name': u'q13.2'}, {u'start': 73900001, u'stain': u'gneg', u'end': 76000000, u'name': u'q13.3'}, {u'start': 76000001, u'stain': u'gpos100', u'end': 84600000, u'name': u'q21.1'}, {u'start': 84600001, u'stain': u'gneg', u'end': 86200000, u'name': u'q21.2'}, {u'start': 86200001, u'stain': u'gpos100', u'end': 91800000, u'name': u'q21.31'}, {u'start': 91800001, u'stain': u'gneg', u'end': 93500000, u'name': u'q21.32'}, {u'start': 93500001, u'stain': u'gpos75', u'end': 98300000, u'name': u'q21.33'}, {u'start': 98300001, u'stain': u'gneg', u'end': 102600000, u'name': u'q22.1'}, {u'start': 102600001, u'stain': u'gpos50', u'end': 103700000, u'name': u'q22.2'}, {u'start': 103700001, u'stain': u'gneg', u'end': 108700000, u'name': u'q22.3'}, {u'start': 108700001, u'stain': u'gpos75', u'end': 116500000, u'name': u'q23'}, {u'start': 116500001, u'stain': u'gneg', u'end': 120900000, u'name': u'q24'}, {u'start': 120900001, u'stain': u'gpos100', u'end': 128700000, u'name': u'q25'}, {u'start': 128700001, u'stain': u'gneg', u'end': 130400000, u'name': u'q26.1'}, {u'start': 130400001, u'stain': u'gpos25', u'end': 133600000, u'name': u'q26.2'}, {u'start': 133600001, u'stain': u'gneg', u'end': 138000000, u'name': u'q26.3'}, {u'start': 138000001, u'stain': u'gpos75', u'end': 140300000, u'name': u'q27.1'}, {u'start': 140300001, u'stain': u'gneg', u'end': 142100000, u'name': u'q27.2'}, {u'start': 142100001, u'stain': u'gpos100', u'end': 147100000, u'name': u'q27.3'}, {u'start': 147100001, u'stain': u'gneg', u'end': 155270560, u'name': u'q28'}], u'start': 1, u'isCircular': 0, u'size': 155270560}, {u'end': 171115067, u'name': u'6', u'cytobands': [{u'start': 58700001, u'stain': u'acen', u'end': 61000000, u'name': u'p11.1'}, {u'start': 57000001, u'stain': u'gneg', u'end': 58700000, u'name': u'p11.2'}, {u'start': 52900001, u'stain': u'gpos100', u'end': 57000000, u'name': u'p12.1'}, {u'start': 51800001, u'stain': u'gneg', u'end': 52900000, u'name': u'p12.2'}, {u'start': 46200001, u'stain': u'gpos100', u'end': 51800000, u'name': u'p12.3'}, {u'start': 40500001, u'stain': u'gneg', u'end': 46200000, u'name': u'p21.1'}, {u'start': 36600001, u'stain': u'gpos25', u'end': 40500000, u'name': u'p21.2'}, {u'start': 33500001, u'stain': u'gneg', u'end': 36600000, u'name': u'p21.31'}, {u'start': 32100001, u'stain': u'gpos25', u'end': 33500000, u'name': u'p21.32'}, {u'start': 30400001, u'stain': u'gneg', u'end': 32100000, u'name': u'p21.33'}, {u'start': 27000001, u'stain': u'gpos50', u'end': 30400000, u'name': u'p22.1'}, {u'start': 25200001, u'stain': u'gneg', u'end': 27000000, u'name': u'p22.2'}, {u'start': 15200001, u'stain': u'gpos75', u'end': 25200000, u'name': u'p22.3'}, {u'start': 13400001, u'stain': u'gneg', u'end': 15200000, u'name': u'p23'}, {u'start': 11600001, u'stain': u'gpos25', u'end': 13400000, u'name': u'p24.1'}, {u'start': 10600001, u'stain': u'gneg', u'end': 11600000, u'name': u'p24.2'}, {u'start': 7100001, u'stain': u'gpos50', u'end': 10600000, u'name': u'p24.3'}, {u'start': 4200001, u'stain': u'gneg', u'end': 7100000, u'name': u'p25.1'}, {u'start': 2300001, u'stain': u'gpos25', u'end': 4200000, u'name': u'p25.2'}, {u'start': 1, u'stain': u'gneg', u'end': 2300000, u'name': u'p25.3'}, {u'start': 61000001, u'stain': u'acen', u'end': 63300000, u'name': u'q11.1'}, {u'start': 63300001, u'stain': u'gneg', u'end': 63400000, u'name': u'q11.2'}, {u'start': 63400001, u'stain': u'gpos100', u'end': 70000000, u'name': u'q12'
}, {u'start': 70000001, u'stain': u'gneg', u'end': 75900000, u'name': u'q13'}, {u'start': 75900001, u'stain': u'gpos50', u'end': 83900000, u'name': u'q14.1'}, {u'start': 83900001, u'stain': u'gneg', u'end': 84900000, u'name': u'q14.2'}, {u'start': 84900001, u'stain': u'gpos50', u'end': 88000000, u'name': u'q14.3'}, {u'start': 88000001, u'stain': u'gneg', u'end': 93100000, u'name': u'q15'}, {u'start': 93100001, u'stain': u'gpos100', u'end': 99500000, u'name': u'q16.1'}, {u'start': 99500001, u'stain': u'gneg', u'end': 100600000, u'name': u'q16.2'}, {u'start': 100600001, u'stain': u'gpos100', u'end': 105500000, u'name': u'q16.3'}, {u'start': 105500001, u'stain': u'gneg', u'end': 114600000, u'name': u'q21'}, {u'start': 114600001, u'stain': u'gpos75', u'end': 118300000, u'name': u'q22.1'}, {u'start': 118300001, u'stain': u'gneg', u'end': 118500000, u'name': u'q22.2'}, {u'start': 118500001, u'stain': u'gpos100', u'end': 126100000, u'name': u'q22.31'}, {u'start': 126100001, u'stain': u'gneg', u'end': 127100000, u'name': u'q22.32'}, {u'start': 127100001, u'stain': u'gpos75', u'end': 130300000, u'name': u'q22.33'}, {u'start': 130300001, u'stain': u'gneg', u'end': 131200000, u'name': u'q23.1'}, {u'start': 131200001, u'stain': u'gpos50', u'end': 135200000, u'name': u'q23.2'}, {u'start': 135200001, u'stain': u'gneg', u'end': 139000000, u'name': u'q23.3'}, {u'start': 139000001, u'stain': u'gpos75', u'end': 142800000, u'name': u'q24.1'}, {u'start': 142800001, u'stain': u'gneg', u'end': 145600000, u'name': u'q24.2'}, {u'start': 145600001, u'stain': u'gpos75', u'end': 149000000, u'name': u'q24.3'}, {u'start': 149000001, u'stain': u'gneg', u'end': 152500000, u'name': u'q25.1'}, {u'start': 152500001, u'stain': u'gpos50', u'end': 155500000, u'name': u'q25.2'}, {u'start': 155500001, u'stain': u'gneg', u'end': 161000000, u'name': u'q25.3'}, {u'start': 161000001, u'stain': u'gpos50', u'end': 164500000, u'name': u'q26'}, {u'start': 164500001, u'stain': u'gneg', u'end': 171115067, u'name': u'q27'}], u'start': 1, u'isCircular': 0, u'size': 171115067}, {u'end': 90354753, u'name': u'16', u'cytobands': [{u'start': 34600001, u'stain': u'acen', u'end': 36600000, u'name': u'p11.1'}, {u'start': 28100001, u'stain': u'gneg', u'end': 34600000, u'name': u'p11.2'}, {u'start': 24200001, u'stain': u'gpos50', u'end': 28100000, u'name': u'p12.1'}, {u'start': 21200001, u'stain': u'gneg', u'end': 24200000, u'name': u'p12.2'}, {u'start': 16800001, u'stain': u'gpos50', u'end': 21200000, u'name': u'p12.3'}, {u'start': 14800001, u'stain': u'gneg', u'end': 16800000, u'name': u'p13.11'}, {u'start': 12600001, u'stain': u'gpos50', u'end': 14800000, u'name': u'p13.12'}, {u'start': 10500001, u'stain': u'gneg', u'end': 12600000, u'name': u'p13.13'}, {u'start': 7900001, u'stain': u'gpos50', u'end': 10500000, u'name': u'p13.2'}, {u'start': 1, u'stain': u'gneg', u'end': 7900000, u'name': u'p13.3'}, {u'start': 36600001, u'stain': u'acen', u'end': 38600000, u'name': u'q11.1'}, {u'start': 38600001, u'stain': u'gvar', u'end': 47000000, u'name': u'q11.2'}, {u'start': 47000001, u'stain': u'gneg', u'end': 52600000, u'name': u'q12.1'}, {u'start': 52600001, u'stain': u'gpos50', u'end': 56700000, u'name': u'q12.2'}, {u'start': 56700001, u'stain': u'gneg', u'end': 57400000, u'name': u'q13'}, {u'start': 57400001, u'stain': u'gpos100', u'end': 66700000, u'name': u'q21'}, {u'start': 66700001, u'stain': u'gneg', u'end': 70800000, u'name': u'q22.1'}, {u'start': 70800001, u'stain': u'gpos50', u'end': 72900000, u'name': u'q22.2'}, {u'start': 72900001, u'stain': u'gneg', u'end': 74100000, u'name': u'q22.3'}, {u'start': 74100001, u'stain': u'gpos75', u'end': 79200000, u'name': u'q23.1'}, {u'start': 79200001, u'stain': u'gneg', u'end': 81700000, u'name': u'q23.2'}, {u'start': 81700001, u'stain': u'gpos50', u'end': 84200000, u'name': u'q23.3'}, {u'start': 84200001, u'stain': u'gneg', u'end': 87100000, u'name': u'q24.1'}, {u'start': 87100001, u'stain': u'gpos25', u'end': 88700000, u'name': u'q24.2'}, {u'start': 88700001, u'stain': u'gneg', u'end': 90354753, u'name': u'q24.3'}], u'start': 1, u'
isCircular': 0, u'size': 90354753}, {u'end': 115169878, u'name': u'13', u'cytobands': [{u'start': 16300001, u'stain': u'acen', u'end': 17900000, u'name': u'p11.1'}, {u'start': 10000001, u'stain': u'gvar', u'end': 16300000, u'name': u'p11.2'}, {u'start': 4500001, u'stain': u'stalk', u'end': 10000000, u'name': u'p12'}, {u'start': 1, u'stain': u'gvar', u'end': 4500000, u'name': u'p13'}, {u'start': 17900001, u'stain': u'acen', u'end': 19500000, u'name': u'q11'}, {u'start': 19500001, u'stain': u'gneg', u'end': 23300000, u'name': u'q12.11'}, {u'start': 23300001, u'stain': u'gpos25', u'end': 25500000, u'name': u'q12.12'}, {u'start': 25500001, u'stain': u'gneg', u'end': 27800000, u'name': u'q12.13'}, {u'start': 27800001, u'stain': u'gpos25', u'end': 28900000, u'name': u'q12.2'}, {u'start': 28900001, u'stain': u'gneg', u'end': 32200000, u'name': u'q12.3'}, {u'start': 32200001, u'stain': u'gpos50', u'end': 34000000, u'name': u'q13.1'}, {u'start': 34000001, u'stain': u'gneg', u'end': 35500000, u'name': u'q13.2'}, {u'start': 35500001, u'stain': u'gpos75', u'end': 40100000, u'name': u'q13.3'}, {u'start': 40100001, u'stain': u'gneg', u'end': 45200000, u'name': u'q14.11'}, {u'start': 45200001, u'stain': u'gpos25', u'end': 45800000, u'name': u'q14.12'}, {u'start': 45800001, u'stain': u'gneg', u'end': 47300000, u'name': u'q14.13'}, {u'start': 47300001, u'stain': u'gpos50', u'end': 50900000, u'name': u'q14.2'}, {u'start': 50900001, u'stain': u'gneg', u'end': 55300000, u'name': u'q14.3'}, {u'start': 55300001, u'stain': u'gpos100', u'end': 59600000, u'name': u'q21.1'}, {u'start': 59600001, u'stain': u'gneg', u'end': 62300000, u'name': u'q21.2'}, {u'start': 62300001, u'stain': u'gpos75', u'end': 65700000, u'name': u'q21.31'}, {u'start': 65700001, u'stain': u'gneg', u'end': 68600000, u'name': u'q21.32'}, {u'start': 68600001, u'stain': u'gpos100', u'end': 73300000, u'name': u'q21.33'}, {u'start': 73300001, u'stain': u'gneg', u'end': 75400000, u'name': u'q22.1'}, {u'start': 75400001, u'stain': u'gpos50', u'end': 77200000, u'name': u'q22.2'}, {u'start': 77200001, u'stain': u'gneg', u'end': 79000000, u'name': u'q22.3'}, {u'start': 79000001, u'stain': u'gpos100', u'end': 87700000, u'name': u'q31.1'}, {u'start': 87700001, u'stain': u'gneg', u'end': 90000000, u'name': u'q31.2'}, {u'start': 90000001, u'stain': u'gpos100', u'end': 95000000, u'name': u'q31.3'}, {u'start': 95000001, u'stain': u'gneg', u'end': 98200000, u'name': u'q32.1'}, {u'start': 98200001, u'stain': u'gpos25', u'end': 99300000, u'name': u'q32.2'}, {u'start': 99300001, u'stain': u'gneg', u'end': 101700000, u'name': u'q32.3'}, {u'start': 101700001, u'stain': u'gpos100', u'end': 104800000, u'name': u'q33.1'}, {u'start': 104800001, u'stain': u'gneg', u'end': 107000000, u'name': u'q33.2'}, {u'start': 107000001, u'stain': u'gpos100', u'end': 110300000, u'name': u'q33.3'}, {u'start': 110300001, u'stain': u'gneg', u'end': 115169878, u'name': u'q34'}], u'start': 1, u'isCircular': 0, u'size': 115169878}, {u'end': 78077248, u'name': u'18', u'cytobands': [{u'start': 15400001, u'stain': u'acen', u'end': 17200000, u'name': u'p11.1'}, {u'start': 10900001, u'stain': u'gneg', u'end': 15400000, u'name': u'p11.21'}, {u'start': 8500001, u'stain': u'gpos25', u'end': 10900000, u'name': u'p11.22'}, {u'start': 7100001, u'stain': u'gneg', u'end': 8500000, u'name': u'p11.23'}, {u'start': 2900001, u'stain': u'gpos50', u'end': 7100000, u'name': u'p11.31'}, {u'start': 1, u'stain': u'gneg', u'end': 2900000, u'name': u'p11.32'}, {u'start': 17200001, u'stain': u'acen', u'end': 19000000, u'name': u'q11.1'}, {u'start': 19000001, u'stain': u'gneg', u'end': 25000000, u'name': u'q11.2'}, {u'start': 25000001, u'stain': u'gpos100', u'end': 32700000, u'name': u'q12.1'}, {u'start': 32700001, u'stain': u'gneg', u'end': 37200000, u'name': u'q12.2'}, {u'start': 37200001, u'stain': u'gpos75', u'end': 43500000, u'name': u'q12.3'}, {u'start': 43500001, u'stain': u'gneg', u'end': 48200000, u'name': u'q21.1'}, {u'start': 48200001, u'stain': u'gpos75', u'end': 53800000, u'name': u'q21.2'}, {u'start': 53800001, u'stain': u'gneg', u'
end': 56200000, u'name': u'q21.31'}, {u'start': 56200001, u'stain': u'gpos50', u'end': 59000000, u'name': u'q21.32'}, {u'start': 59000001, u'stain': u'gneg', u'end': 61600000, u'name': u'q21.33'}, {u'start': 61600001, u'stain': u'gpos100', u'end': 66800000, u'name': u'q22.1'}, {u'start': 66800001, u'stain': u'gneg', u'end': 68700000, u'name': u'q22.2'}, {u'start': 68700001, u'stain': u'gpos25', u'end': 73100000, u'name': u'q22.3'}, {u'start': 73100001, u'stain': u'gneg', u'end': 78077248, u'name': u'q23'}], u'start': 1, u'isCircular': 0, u'size': 78077248}, {u'end': 249250621, u'name': u'1', u'cytobands': [{u'start': 121500001, u'stain': u'acen', u'end': 125000000, u'name': u'p11.1'}, {u'start': 120600001, u'stain': u'gneg', u'end': 121500000, u'name': u'p11.2'}, {u'start': 117800001, u'stain': u'gpos50', u'end': 120600000, u'name': u'p12'}, {u'start': 116100001, u'stain': u'gneg', u'end': 117800000, u'name': u'p13.1'}, {u'start': 111800001, u'stain': u'gpos50', u'end': 116100000, u'name': u'p13.2'}, {u'start': 107200001, u'stain': u'gneg', u'end': 111800000, u'name': u'p13.3'}, {u'start': 102200001, u'stain': u'gpos100', u'end': 107200000, u'name': u'p21.1'}, {u'start': 99700001, u'stain': u'gneg', u'end': 102200000, u'name': u'p21.2'}, {u'start': 94700001, u'stain': u'gpos75', u'end': 99700000, u'name': u'p21.3'}, {u'start': 92000001, u'stain': u'gneg', u'end': 94700000, u'name': u'p22.1'}, {u'start': 88400001, u'stain': u'gpos75', u'end': 92000000, u'name': u'p22.2'}, {u'start': 84900001, u'stain': u'gneg', u'end': 88400000, u'name': u'p22.3'}, {u'start': 69700001, u'stain': u'gpos100', u'end': 84900000, u'name': u'p31.1'}, {u'start': 68900001, u'stain': u'gneg', u'end': 69700000, u'name': u'p31.2'}, {u'start': 61300001, u'stain': u'gpos50', u'end': 68900000, u'name': u'p31.3'}, {u'start': 59000001, u'stain': u'gneg', u'end': 61300000, u'name': u'p32.1'}, {u'start': 56100001, u'stain': u'gpos50', u'end': 59000000, u'name': u'p32.2'}, {u'start': 50700001, u'stain': u'gneg', u'end': 56100000, u'name': u'p32.3'}, {u'start': 46800001, u'stain': u'gpos75', u'end': 50700000, u'name': u'p33'}, {u'start': 44100001, u'stain': u'gneg', u'end': 46800000, u'name': u'p34.1'}, {u'start': 40100001, u'stain': u'gpos25', u'end': 44100000, u'name': u'p34.2'}, {u'start': 34600001, u'stain': u'gneg', u'end': 40100000, u'name': u'p34.3'}, {u'start': 32400001, u'stain': u'gpos25', u'end': 34600000, u'name': u'p35.1'}, {u'start': 30200001, u'stain': u'gneg', u'end': 32400000, u'name': u'p35.2'}, {u'start': 28000001, u'stain': u'gpos25', u'end': 30200000, u'name': u'p35.3'}, {u'start': 23900001, u'stain': u'gneg', u'end': 28000000, u'name': u'p36.11'}, {u'start': 20400001, u'stain': u'gpos25', u'end': 23900000, u'name': u'p36.12'}, {u'start': 16200001, u'stain': u'gneg', u'end': 20400000, u'name': u'p36.13'}, {u'start': 12700001, u'stain': u'gpos50', u'end': 16200000, u'name': u'p36.21'}, {u'start': 9200001, u'stain': u'gneg', u'end': 12700000, u'name': u'p36.22'}, {u'start': 7200001, u'stain': u'gpos25', u'end': 9200000, u'name': u'p36.23'}, {u'start': 5400001, u'stain': u'gneg', u'end': 7200000, u'name': u'p36.31'}, {u'start': 2300001, u'stain': u'gpos25', u'end': 5400000, u'name': u'p36.32'}, {u'start': 1, u'stain': u'gneg', u'end': 2300000, u'name': u'p36.33'}, {u'start': 125000001, u'stain': u'acen', u'end': 128900000, u'name': u'q11'}, {u'start': 128900001, u'stain': u'gvar', u'end': 142600000, u'name': u'q12'}, {u'start': 142600001, u'stain': u'gneg', u'end': 147000000, u'name': u'q21.1'}, {u'start': 147000001, u'stain': u'gpos50', u'end': 150300000, u'name': u'q21.2'}, {u'start': 150300001, u'stain': u'gneg', u'end': 155000000, u'name': u'q21.3'}, {u'start': 155000001, u'stain': u'gpos50', u'end': 156500000, u'name': u'q22'}, {u'start': 156500001, u'stain': u'gneg', u'end': 159100000, u'name': u'q23.1'}, {u'start': 159100001, u'stain': u'gpos50', u'end': 160500000, u'name': u'q23.2'}, {u'start': 160500001, u'stain': u'gneg', u'end': 165500000, u'name': u'q23.3'}, {u'start': 165500001, u'stain': u'gpos50', u'end': 167200000, u'name': 
u'q24.1'}, {u'start': 167200001, u'stain': u'gneg', u'end': 170900000, u'name': u'q24.2'}, {u'start': 170900001, u'stain': u'gpos75', u'end': 172900000, u'name': u'q24.3'}, {u'start': 172900001, u'stain': u'gneg', u'end': 176000000, u'name': u'q25.1'}, {u'start': 176000001, u'stain': u'gpos50', u'end': 180300000, u'name': u'q25.2'}, {u'start': 180300001, u'stain': u'gneg', u'end': 185800000, u'name': u'q25.3'}, {u'start': 185800001, u'stain': u'gpos100', u'end': 190800000, u'name': u'q31.1'}, {u'start': 190800001, u'stain': u'gneg', u'end': 193800000, u'name': u'q31.2'}, {u'start': 193800001, u'stain': u'gpos100', u'end': 198700000, u'name': u'q31.3'}, {u'start': 198700001, u'stain': u'gneg', u'end': 207200000, u'name': u'q32.1'}, {u'start': 207200001, u'stain': u'gpos25', u'end': 211500000, u'name': u'q32.2'}, {u'start': 211500001, u'stain': u'gneg', u'end': 214500000, u'name': u'q32.3'}, {u'start': 214500001, u'stain': u'gpos100', u'end': 224100000, u'name': u'q41'}, {u'start': 224100001, u'stain': u'gneg', u'end': 224600000, u'name': u'q42.11'}, {u'start': 224600001, u'stain': u'gpos25', u'end': 227000000, u'name': u'q42.12'}, {u'start': 227000001, u'stain': u'gneg', u'end': 230700000, u'name': u'q42.13'}, {u'start': 230700001, u'stain': u'gpos50', u'end': 234700000, u'name': u'q42.2'}, {u'start': 234700001, u'stain': u'gneg', u'end': 236600000, u'name': u'q42.3'}, {u'start': 236600001, u'stain': u'gpos75', u'end': 243700000, u'name': u'q43'}, {u'start': 243700001, u'stain': u'gneg', u'end': 249250621, u'name': u'q44'}], u'start': 1, u'isCircular': 0, u'size': 249250621}, {u'end': 51304566, u'name': u'22', u'cytobands': [{u'start': 12200001, u'stain': u'acen', u'end': 14700000, u'name': u'p11.1'}, {u'start': 8300001, u'stain': u'gvar', u'end': 12200000, u'name': u'p11.2'}, {u'start': 3800001, u'stain': u'stalk', u'end': 8300000, u'name': u'p12'}, {u'start': 1, u'stain': u'gvar', u'end': 3800000, u'name': u'p13'}, {u'start': 14700001, u'stain': u'acen', u'end': 17900000, u'name': u'q11.1'}, {u'start': 17900001, u'stain': u'gneg', u'end': 22200000, u'name': u'q11.21'}, {u'start': 22200001, u'stain': u'gpos25', u'end': 23500000, u'name': u'q11.22'}, {u'start': 23500001, u'stain': u'gneg', u'end': 25900000, u'name': u'q11.23'}, {u'start': 25900001, u'stain': u'gpos50', u'end': 29600000, u'name': u'q12.1'}, {u'start': 29600001, u'stain': u'gneg', u'end': 32200000, u'name': u'q12.2'}, {u'start': 32200001, u'stain': u'gpos50', u'end': 37600000, u'name': u'q12.3'}, {u'start': 37600001, u'stain': u'gneg', u'end': 41000000, u'name': u'q13.1'}, {u'start': 41000001, u'stain': u'gpos50', u'end': 44200000, u'name': u'q13.2'}, {u'start': 44200001, u'stain': u'gneg', u'end': 48400000, u'name': u'q13.31'}, {u'start': 48400001, u'stain': u'gpos50', u'end': 49400000, u'name': u'q13.32'}, {u'start': 49400001, u'stain': u'gneg', u'end': 51304566, u'name': u'q13.33'}], u'start': 1, u'isCircular': 0, u'size': 51304566}, {u'end': 81195210, u'name': u'17', u'cytobands': [{u'start': 22200001, u'stain': u'acen', u'end': 24000000, u'name': u'p11.1'}, {u'start': 16000001, u'stain': u'gneg', u'end': 22200000, u'name': u'p11.2'}, {u'start': 10700001, u'stain': u'gpos75', u'end': 16000000, u'name': u'p12'}, {u'start': 6500001, u'stain': u'gneg', u'end': 10700000, u'name': u'p13.1'}, {u'start': 3300001, u'stain': u'gpos50', u'end': 6500000, u'name': u'p13.2'}, {u'start': 1, u'stain': u'gneg', u'end': 3300000, u'name': u'p13.3'}, {u'start': 24000001, u'stain': u'acen', u'end': 25800000, u'name': u'q11.1'}, {u'start': 25800001, u'stain': u'gneg', u'end': 31800000, u'name': u'q11.2'}, {u'start': 31800001, u'stain': u'gpos50', u'end': 38100000, u'name': u'q12'}, {u'start': 38100001, u'stain': u'gneg', u'end': 38400000, u'name': u'q21.1'}, {u'start': 38400001, u'stain': u'gpos25', u'end': 40900000, u'name': u'q21.2'}, {u'start': 40900001, u'stain': u'gneg', u'end': 44900000, u'name': u'q21.31'}, {u'start': 44900001, u'stain': u'gpos25', u'end': 47400000, u'name': u'q21.32'}, {u'start': 47400001, u'stain': u'gneg', u'end': 50200000, u'name': u'q21.33'}, {
u'start': 50200001, u'stain': u'gpos75', u'end': 57600000, u'name': u'q22'}, {u'start': 57600001, u'stain': u'gneg', u'end': 58300000, u'name': u'q23.1'}, {u'start': 58300001, u'stain': u'gpos75', u'end': 61100000, u'name': u'q23.2'}, {u'start': 61100001, u'stain': u'gneg', u'end': 62600000, u'name': u'q23.3'}, {u'start': 62600001, u'stain': u'gpos50', u'end': 64200000, u'name': u'q24.1'}, {u'start': 64200001, u'stain': u'gneg', u'end': 67100000, u'name': u'q24.2'}, {u'start': 67100001, u'stain': u'gpos75', u'end': 70900000, u'name': u'q24.3'}, {u'start': 70900001, u'stain': u'gneg', u'end': 74800000, u'name': u'q25.1'}, {u'start': 74800001, u'stain': u'gpos25', u'end': 75300000, u'name': u'q25.2'}, {u'start': 75300001, u'stain': u'gneg', u'end': 81195210, u'name': u'q25.3'}], u'start': 1, u'isCircular': 0, u'size': 81195210}, {u'end': 243199373, u'name': u'2', u'cytobands': [{u'start': 90500001, u'stain': u'acen', u'end': 93300000, u'name': u'p11.1'}, {u'start': 83300001, u'stain': u'gneg', u'end': 90500000, u'name': u'p11.2'}, {u'start': 75000001, u'stain': u'gpos100', u'end': 83300000, u'name': u'p12'}, {u'start': 73500001, u'stain': u'gneg', u'end': 75000000, u'name': u'p13.1'}, {u'start': 71500001, u'stain': u'gpos50', u'end': 73500000, u'name': u'p13.2'}, {u'start': 68600001, u'stain': u'gneg', u'end': 71500000, u'name': u'p13.3'}, {u'start': 64100001, u'stain': u'gpos50', u'end': 68600000, u'name': u'p14'}, {u'start': 61300001, u'stain': u'gneg', u'end': 64100000, u'name': u'p15'}, {u'start': 55000001, u'stain': u'gpos100', u'end': 61300000, u'name': u'p16.1'}, {u'start': 52900001, u'stain': u'gneg', u'end': 55000000, u'name': u'p16.2'}, {u'start': 47800001, u'stain': u'gpos100', u'end': 52900000, u'name': u'p16.3'}, {u'start': 41800001, u'stain': u'gneg', u'end': 47800000, u'name': u'p21'}, {u'start': 38600001, u'stain': u'gpos50', u'end': 41800000, u'name': u'p22.1'}, {u'start': 36600001, u'stain': u'gneg', u'end': 38600000, u'name': u'p22.2'}, {u'start': 32100001, u'stain': u'gpos75', u'end': 36600000, u'name': u'p22.3'}, {u'start': 30000001, u'stain': u'gneg', u'end': 32100000, u'name': u'p23.1'}, {u'start': 27900001, u'stain': u'gpos25', u'end': 30000000, u'name': u'p23.2'}, {u'start': 24000001, u'stain': u'gneg', u'end': 27900000, u'name': u'p23.3'}, {u'start': 19200001, u'stain': u'gpos75', u'end': 24000000, u'name': u'p24.1'}, {u'start': 16700001, u'stain': u'gneg', u'end': 19200000, u'name': u'p24.2'}, {u'start': 12200001, u'stain': u'gpos75', u'end': 16700000, u'name': u'p24.3'}, {u'start': 7100001, u'stain': u'gneg', u'end': 12200000, u'name': u'p25.1'}, {u'start': 4400001, u'stain': u'gpos50', u'end': 7100000, u'name': u'p25.2'}, {u'start': 1, u'stain': u'gneg', u'end': 4400000, u'name': u'p25.3'}, {u'start': 93300001, u'stain': u'acen', u'end': 96800000, u'name': u'q11.1'}, {u'start': 96800001, u'stain': u'gneg', u'end': 102700000, u'name': u'q11.2'}, {u'start': 102700001, u'stain': u'gpos50', u'end': 106000000, u'name': u'q12.1'}, {u'start': 106000001, u'stain': u'gneg', u'end': 107500000, u'name': u'q12.2'}, {u'start': 107500001, u'stain': u'gpos25', u'end': 110200000, u'name': u'q12.3'}, {u'start': 110200001, u'stain': u'gneg', u'end': 114400000, u'name': u'q13'}, {u'start': 114400001, u'stain': u'gpos50', u'end': 118800000, u'name': u'q14.1'}, {u'start': 118800001, u'stain': u'gneg', u'end': 122400000, u'name': u'q14.2'}, {u'start': 122400001, u'stain': u'gpos50', u'end': 129900000, u'name': u'q14.3'}, {u'start': 129900001, u'stain': u'gneg', u'end': 132500000, u'name': u'q21.1'}, {u'start': 132500001, u'stain': u'gpos25', u'end': 135100000, u'name': u'q21.2'}, {u'start': 135100001, u'stain': u'gneg', u'end': 136800000, u'name': u'q21.3'}, {u'start': 136800001, u'stain': u'gpos100', u'end': 142200000, u'name': u'q22.1'}, {u'start': 142200001, u'stain': u'gneg', u'end': 144100000, u'name': u'q22.2'}, {u'start': 144100001, u'stain': u'gpos100', u'end': 148700000, u'name': u'q22.3'}, {u'start': 148700001, u'stain': u'gneg', u'end': 149900000, u'name': u'q23.1'}, {u'start': 149900001, u'stain': u'
gpos25', u'end': 150500000, u'name': u'q23.2'}, {u'start': 150500001, u'stain': u'gneg', u'end': 154900000, u'name': u'q23.3'}, {u'start': 154900001, u'stain': u'gpos75', u'end': 159800000, u'name': u'q24.1'}, {u'start': 159800001, u'stain': u'gneg', u'end': 163700000, u'name': u'q24.2'}, {u'start': 163700001, u'stain': u'gpos75', u'end': 169700000, u'name': u'q24.3'}, {u'start': 169700001, u'stain': u'gneg', u'end': 178000000, u'name': u'q31.1'}, {u'start': 178000001, u'stain': u'gpos50', u'end': 180600000, u'name': u'q31.2'}, {u'start': 180600001, u'stain': u'gneg', u'end': 183000000, u'name': u'q31.3'}, {u'start': 183000001, u'stain': u'gpos75', u'end': 189400000, u'name': u'q32.1'}, {u'start': 189400001, u'stain': u'gneg', u'end': 191900000, u'name': u'q32.2'}, {u'start': 191900001, u'stain': u'gpos75', u'end': 197400000, u'name': u'q32.3'}, {u'start': 197400001, u'stain': u'gneg', u'end': 203300000, u'name': u'q33.1'}, {u'start': 203300001, u'stain': u'gpos50', u'end': 204900000, u'name': u'q33.2'}, {u'start': 204900001, u'stain': u'gneg', u'end': 209000000, u'name': u'q33.3'}, {u'start': 209000001, u'stain': u'gpos100', u'end': 215300000, u'name': u'q34'}, {u'start': 215300001, u'stain': u'gneg', u'end': 221500000, u'name': u'q35'}, {u'start': 221500001, u'stain': u'gpos75', u'end': 225200000, u'name': u'q36.1'}, {u'start': 225200001, u'stain': u'gneg', u'end': 226100000, u'name': u'q36.2'}, {u'start': 226100001, u'stain': u'gpos100', u'end': 231000000, u'name': u'q36.3'}, {u'start': 231000001, u'stain': u'gneg', u'end': 235600000, u'name': u'q37.1'}, {u'start': 235600001, u'stain': u'gpos50', u'end': 237300000, u'name': u'q37.2'}, {u'start': 237300001, u'stain': u'gneg', u'end': 243199373, u'name': u'q37.3'}], u'start': 1, u'isCircular': 0, u'size': 243199373}, {u'end': 10000, u'name': u'Y', u'cytobands': [{u'start': 11600001, u'stain': u'acen', u'end': 12500000, u'name': u'p11.1'}, {u'start': 3000001, u'stain': u'gneg', u'end': 11600000, u'name': u'p11.2'}, {u'start': 2500001, u'stain': u'gpos50', u'end': 3000000, u'name': u'p11.31'}, {u'start': 1, u'stain': u'gneg', u'end': 2500000, u'name': u'p11.32'}, {u'start': 12500001, u'stain': u'acen', u'end': 13400000, u'name': u'q11.1'}, {u'start': 13400001, u'stain': u'gneg', u'end': 15100000, u'name': u'q11.21'}, {u'start': 15100001, u'stain': u'gpos50', u'end': 19800000, u'name': u'q11.221'}, {u'start': 19800001, u'stain': u'gneg', u'end': 22100000, u'name': u'q11.222'}, {u'start': 22100001, u'stain': u'gpos50', u'end': 26200000, u'name': u'q11.223'}, {u'start': 26200001, u'stain': u'gneg', u'end': 28800000, u'name': u'q11.23'}, {u'start': 28800001, u'stain': u'gvar', u'end': 59373566, u'name': u'q12'}], u'start': 1, u'isCircular': 0, u'size': 59373566}, {u'end': 59034049, u'name': u'Y', u'cytobands': [{u'start': 11600001, u'stain': u'acen', u'end': 12500000, u'name': u'p11.1'}, {u'start': 3000001, u'stain': u'gneg', u'end': 11600000, u'name': u'p11.2'}, {u'start': 2500001, u'stain': u'gpos50', u'end': 3000000, u'name': u'p11.31'}, {u'start': 1, u'stain': u'gneg', u'end': 2500000, u'name': u'p11.32'}, {u'start': 12500001, u'stain': u'acen', u'end': 13400000, u'name': u'q11.1'}, {u'start': 13400001, u'stain': u'gneg', u'end': 15100000, u'name': u'q11.21'}, {u'start': 15100001, u'stain': u'gpos50', u'end': 19800000, u'name': u'q11.221'}, {u'start': 19800001, u'stain': u'gneg', u'end': 22100000, u'name': u'q11.222'}, {u'start': 22100001, u'stain': u'gpos50', u'end': 26200000, u'name': u'q11.223'}, {u'start': 26200001, u'stain': u'gneg', u'end': 28800000, u'name': u'q11.23'}, {u'start': 28800001, u'stain': u'gvar', u'end': 59373566, u'name': u'q12'}], u'start': 2649521, u'isCircular': 0, u'size': 59373566}, {u'end': 159138663, u'name': u'7', u'cytobands': [{u'start': 58000001, u'stain': u'acen', u'end': 59900000, u'name': u'p11.1'}, {u'start': 54000001, u'stain': u'gneg', u'end': 58000000, u'name': u'p11.2'}, {u'start': 50500001, u'stain': u'gpos75', u'end': 54000000, u'name': u'p12.1'}, {u'start': 49000001, u'stain': u'gneg', u'end': 50500000, u'name': u'p12.2'}, {u'
start': 45400001, u'stain': u'gpos75', u'end': 49000000, u'name': u'p12.3'}, {u'start': 43300001, u'stain': u'gneg', u'end': 45400000, u'name': u'p13'}, {u'start': 37200001, u'stain': u'gpos75', u'end': 43300000, u'name': u'p14.1'}, {u'start': 35000001, u'stain': u'gneg', u'end': 37200000, u'name': u'p14.2'}, {u'start': 28800001, u'stain': u'gpos75', u'end': 35000000, u'name': u'p14.3'}, {u'start': 28000001, u'stain': u'gneg', u'end': 28800000, u'name': u'p15.1'}, {u'start': 25500001, u'stain': u'gpos50', u'end': 28000000, u'name': u'p15.2'}, {u'start': 20900001, u'stain': u'gneg', u'end': 25500000, u'name': u'p15.3'}, {u'start': 16500001, u'stain': u'gpos100', u'end': 20900000, u'name': u'p21.1'}, {u'start': 13800001, u'stain': u'gneg', u'end': 16500000, u'name': u'p21.2'}, {u'start': 7300001, u'stain': u'gpos100', u'end': 13800000, u'name': u'p21.3'}, {u'start': 4500001, u'stain': u'gneg', u'end': 7300000, u'name': u'p22.1'}, {u'start': 2800001, u'stain': u'gpos25', u'end': 4500000, u'name': u'p22.2'}, {u'start': 1, u'stain': u'gneg', u'end': 2800000, u'name': u'p22.3'}, {u'start': 59900001, u'stain': u'acen', u'end': 61700000, u'name': u'q11.1'}, {u'start': 61700001, u'stain': u'gneg', u'end': 67000000, u'name': u'q11.21'}, {u'start': 67000001, u'stain': u'gpos50', u'end': 72200000, u'name': u'q11.22'}, {u'start': 72200001, u'stain': u'gneg', u'end': 77500000, u'name': u'q11.23'}, {u'start': 77500001, u'stain': u'gpos100', u'end': 86400000, u'name': u'q21.11'}, {u'start': 86400001, u'stain': u'gneg', u'end': 88200000, u'name': u'q21.12'}, {u'start': 88200001, u'stain': u'gpos75', u'end': 91100000, u'name': u'q21.13'}, {u'start': 91100001, u'stain': u'gneg', u'end': 92800000, u'name': u'q21.2'}, {u'start': 92800001, u'stain': u'gpos75', u'end': 98000000, u'name': u'q21.3'}, {u'start': 98000001, u'stain': u'gneg', u'end': 103800000, u'name': u'q22.1'}, {u'start': 103800001, u'stain': u'gpos50', u'end': 104500000, u'name': u'q22.2'}, {u'start': 104500001, u'stain': u'gneg', u'end': 107400000, u'name': u'q22.3'}, {u'start': 107400001, u'stain': u'gpos75', u'end': 114600000, u'name': u'q31.1'}, {u'start': 114600001, u'stain': u'gneg', u'end': 117400000, u'name': u'q31.2'}, {u'start': 117400001, u'stain': u'gpos75', u'end': 121100000, u'name': u'q31.31'}, {u'start': 121100001, u'stain': u'gneg', u'end': 123800000, u'name': u'q31.32'}, {u'start': 123800001, u'stain': u'gpos75', u'end': 127100000, u'name': u'q31.33'}, {u'start': 127100001, u'stain': u'gneg', u'end': 129200000, u'name': u'q32.1'}, {u'start': 129200001, u'stain': u'gpos25', u'end': 130400000, u'name': u'q32.2'}, {u'start': 130400001, u'stain': u'gneg', u'end': 132600000, u'name': u'q32.3'}, {u'start': 132600001, u'stain': u'gpos50', u'end': 138200000, u'name': u'q33'}, {u'start': 138200001, u'stain': u'gneg', u'end': 143100000, u'name': u'q34'}, {u'start': 143100001, u'stain': u'gpos75', u'end': 147900000, u'name': u'q35'}, {u'start': 147900001, u'stain': u'gneg', u'end': 152600000, u'name': u'q36.1'}, {u'start': 152600001, u'stain': u'gpos25', u'end': 155100000, u'name': u'q36.2'}, {u'start': 155100001, u'stain': u'gneg', u'end': 159138663, u'name': u'q36.3'}], u'start': 1, u'isCircular': 0, u'size': 159138663}, {u'end': 48129895, u'name': u'21', u'cytobands': [{u'start': 10900001, u'stain': u'acen', u'end': 13200000, u'name': u'p11.1'}, {u'start': 6800001, u'stain': u'gvar', u'end': 10900000, u'name': u'p11.2'}, {u'start': 2800001, u'stain': u'stalk', u'end': 6800000, u'name': u'p12'}, {u'start': 1, u'stain': u'gvar', u'end': 2800000, u'name': u'p13'}, {u'start': 13200001, u'stain': u'acen', u'end': 14300000, u'name': u'q11.1'}, {u'start': 14300001, u'stain': u'gneg', u'end': 16400000, u'name': u'q11.2'}, {u'start': 16400001, u'stain': u'gpos100', u'end': 24000000, u'name': u'q21.1'}, {u'start': 24000001, u'stain': u'gneg', u'end': 26800000, u'name': u'q21.2'}, {u'start': 26800001, u'stain': u'gpos75', u'end': 31500000, u'name': u'q21.3'}, {u'start': 31500001, u'stain': u'gneg', u'end': 35800000, u'name': u'q22.11'}, {u'start': 35800001, u'stain': u'gpos50', 
u'end': 37800000, u'name': u'q22.12'}, {u'start': 37800001, u'stain': u'gneg', u'end': 39700000, u'name': u'q22.13'}, {u'start': 39700001, u'stain': u'gpos50', u'end': 42600000, u'name': u'q22.2'}, {u'start': 42600001, u'stain': u'gneg', u'end': 48129895, u'name': u'q22.3'}], u'start': 1, u'isCircular': 0, u'size': 48129895}, {u'end': 135006516, u'name': u'11', u'cytobands': [{u'start': 51600001, u'stain': u'acen', u'end': 53700000, u'name': u'p11.11'}, {u'start': 48800001, u'stain': u'gpos75', u'end': 51600000, u'name': u'p11.12'}, {u'start': 43500001, u'stain': u'gneg', u'end': 48800000, u'name': u'p11.2'}, {u'start': 36400001, u'stain': u'gpos100', u'end': 43500000, u'name': u'p12'}, {u'start': 31000001, u'stain': u'gneg', u'end': 36400000, u'name': u'p13'}, {u'start': 27200001, u'stain': u'gpos75', u'end': 31000000, u'name': u'p14.1'}, {u'start': 26100001, u'stain': u'gneg', u'end': 27200000, u'name': u'p14.2'}, {u'start': 21700001, u'stain': u'gpos100', u'end': 26100000, u'name': u'p14.3'}, {u'start': 16200001, u'stain': u'gneg', u'end': 21700000, u'name': u'p15.1'}, {u'start': 12700001, u'stain': u'gpos50', u'end': 16200000, u'name': u'p15.2'}, {u'start': 10700001, u'stain': u'gneg', u'end': 12700000, u'name': u'p15.3'}, {u'start': 2800001, u'stain': u'gpos50', u'end': 10700000, u'name': u'p15.4'}, {u'start': 1, u'stain': u'gneg', u'end': 2800000, u'name': u'p15.5'}, {u'start': 53700001, u'stain': u'acen', u'end': 55700000, u'name': u'q11'}, {u'start': 55700001, u'stain': u'gpos75', u'end': 59900000, u'name': u'q12.1'}, {u'start': 59900001, u'stain': u'gneg', u'end': 61700000, u'name': u'q12.2'}, {u'start': 61700001, u'stain': u'gpos25', u'end': 63400000, u'name': u'q12.3'}, {u'start': 63400001, u'stain': u'gneg', u'end': 65900000, u'name': u'q13.1'}, {u'start': 65900001, u'stain': u'gpos25', u'end': 68400000, u'name': u'q13.2'}, {u'start': 68400001, u'stain': u'gneg', u'end': 70400000, u'name': u'q13.3'}, {u'start': 70400001, u'stain': u'gpos50', u'end': 75200000, u'name': u'q13.4'}, {u'start': 75200001, u'stain': u'gneg', u'end': 77100000, u'name': u'q13.5'}, {u'start': 77100001, u'stain': u'gpos100', u'end': 85600000, u'name': u'q14.1'}, {u'start': 85600001, u'stain': u'gneg', u'end': 88300000, u'name': u'q14.2'}, {u'start': 88300001, u'stain': u'gpos100', u'end': 92800000, u'name': u'q14.3'}, {u'start': 92800001, u'stain': u'gneg', u'end': 97200000, u'name': u'q21'}, {u'start': 97200001, u'stain': u'gpos100', u'end': 102100000, u'name': u'q22.1'}, {u'start': 102100001, u'stain': u'gneg', u'end': 102900000, u'name': u'q22.2'}, {u'start': 102900001, u'stain': u'gpos100', u'end': 110400000, u'name': u'q22.3'}, {u'start': 110400001, u'stain': u'gneg', u'end': 112500000, u'name': u'q23.1'}, {u'start': 112500001, u'stain': u'gpos50', u'end': 114500000, u'name': u'q23.2'}, {u'start': 114500001, u'stain': u'gneg', u'end': 121200000, u'name': u'q23.3'}, {u'start': 121200001, u'stain': u'gpos50', u'end': 123900000, u'name': u'q24.1'}, {u'start': 123900001, u'stain': u'gneg', u'end': 127800000, u'name': u'q24.2'}, {u'start': 127800001, u'stain': u'gpos50', u'end': 130800000, u'name': u'q24.3'}, {u'start': 130800001, u'stain': u'gneg', u'end': 135006516, u'name': u'q25'}], u'start': 1, u'isCircular': 0, u'size': 135006516}, {u'end': 16569, u'name': u'MT', u'cytobands': [{u'start': 1, u'stain': u'gneg', u'end': 16569, u'name': u''}], u'start': 1, u'isCircular': 0, u'size': 16569}], u'species': u'Homo sapiens'}
```
# genome_sequence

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
  "required": [
    "_chunkIds", 
    "assembly", 
    "chunkId", 
    "end", 
    "sequence", 
    "sequenceName", 
    "sequenceType", 
    "start"
  ], 
  "type": "object"
}
```

Please, find below an example of a document stored in the gene collection. Tip: you can copy-paste the code below into a json editor to improve visualization (e.g. http://jsoneditoronline.org/):

```
{u'end': 1999, u'sequence': u'NNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNN', u'_chunkIds': [u'1_0_2k'], u'chunkId': u'1_0_2k', u'start': 1, u'sequenceName': u'1', u'assembly': u'GRCh37', u'sequenceType': u'chromosome'}
```
# conservation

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
  "required": [
    "_chunkIds", 
    "chromosome", 
    "chunkId", 
    "end", 
    "start", 
    "type", 
    "values"
  ], 
  "type": "object"
}
```

Please, find below an example of a document stored in the gene collection. Tip: you can copy-paste the code below into a json editor to improve visualization (e.g. http://jsoneditoronline.org/):

```
{u'end': 2269999, u'_chunkIds': [u'8_1134_2k'], u'chunkId': 1134, u'start': 2269849, u'values': [0.006, 0.013, 0.018, 0.024, 0.028, 0.031, 0.033, 0.034, 0.035, 0.034, 0.032, 0.036, 0.038, 0.04, 0.041, 0.049, 0.055, 0.058, 0.06, 0.06, 0.057, 0.052, 0.054, 0.054, 0.052, 0.038, 0.03, 0.02, 0.006, 0.001, 0.001, 0.001, 0.0, 0.001, 0.001, 0.003, 0.004, 0.007, 0.008, 0.009, 0.009, 0.007, 0.007, 0.007, 0.008, 0.014, 0.017, 0.027, 0.035, 0.04, 0.043, 0.045, 0.045, 0.043, 0.04, 0.045, 0.048, 0.052, 0.054, 0.056, 0.058, 0.059, 0.059, 0.059, 0.055, 0.053, 0.051, 0.048, 0.044, 0.04, 0.035, 0.03, 0.031, 0.031, 0.031, 0.031, 0.03, 0.028, 0.026, 0.023, 0.026, 0.028, 0.03, 0.03, 0.03, 0.03, 0.029, 0.027, 0.024, 0.02, 0.016, 0.016, 0.016, 0.015, 0.014, 0.012, 0.009, 0.006, 0.006, 0.005, 0.003, 0.004, 0.004, 0.005, 0.006, 0.007, 0.007, 0.006, 0.005, 0.007, 0.007, 0.007, 0.007, 0.009, 0.01, 0.011, 0.011, 0.016, 0.02, 0.023, 0.025, 0.027, 0.028, 0.028, 0.028, 0.027, 0.025, 0.022, 0.019, 0.015, 0.011, 0.006, 0.004, 0.005, 0.005, 0.004, 0.006, 0.006, 0.007, 0.007, 0.009, 0.018, 0.026, 0.033, 0.039, 0.045, 0.05, 0.053, 0.057, 0.059], u'type': u'phastCons', u'chromosome': u'8'}
```
# protein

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
              "required": [
                "evidence", 
                "value"
              ], 
              "type": "object"
            }, 
            "type": {
              "type": "string"
            }
          }, 
          "required": [
            "event", 
            "evidence", 
            "interactant", 
            "isoform", 
            "link", 
            "location", 
            "subcellularLocation", 
            "text", 
            "type"
          ], 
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
                  "required": [
                    "type", 
                    "value"
                  ], 
                  "type": "object"
                }
              ], 
              "type": "array"
            }, 
            "type": {
              "type": "string"
            }
          }, 
          "required": [
            "evidence", 
            "id", 
            "property", 
            "type"
          ], 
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
                  "required": [
                    "evidence", 
                    "position", 
                    "status"
                  ], 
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
                  "required": [
                    "evidence", 
                    "position", 
                    "status"
                  ], 
                  "type": "object"
                }
              }, 
              "required": [
                "begin", 
                "end"
              ], 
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
          "required": [
            "description", 
            "evidence", 
            "id", 
            "location", 
            "type", 
            "variation"
          ], 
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
                  "required": [
                    "evidence", 
                    "type", 
                    "value"
                  ], 
                  "type": "object"
                }
              ], 
              "type": "array"
            }
          }, 
          "required": [
            "name"
          ], 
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
          "required": [
            "evidence", 
            "id", 
            "value"
          ], 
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
              "required": [
                "evidence", 
                "id", 
                "property", 
                "type"
              ], 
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
          "required": [
            "taxon"
          ], 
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
              "required": [
                "type", 
                "value"
              ], 
              "type": "object"
            }
          ], 
          "type": "array"
        }
      }, 
      "required": [
        "dbReference", 
        "evidence", 
        "lineage", 
        "name"
      ], 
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
                  "required": [
                    "evidence", 
                    "value"
                  ], 
                  "type": "object"
                }, 
                "shortName": {
                  "items": [], 
                  "type": "array"
                }
              }, 
              "required": [
                "ecNumber", 
                "fullName", 
                "shortName"
              ], 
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
              "required": [
                "evidence", 
                "value"
              ], 
              "type": "object"
            }, 
            "shortName": {
              "items": [], 
              "type": "array"
            }
          }, 
          "required": [
            "ecNumber", 
            "fullName", 
            "shortName"
          ], 
          "type": "object"
        }, 
        "submittedName": {
          "items": [], 
          "type": "array"
        }
      }, 
      "required": [
        "alternativeName", 
        "cdAntigenName", 
        "component", 
        "domain", 
        "innName", 
        "recommendedName", 
        "submittedName"
      ], 
      "type": "object"
    }, 
    "proteinExistence": {
      "properties": {
        "type": {
          "type": "string"
        }
      }, 
      "required": [
        "type"
      ], 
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
                          "required": [
                            "name"
                          ], 
                          "type": "object"
                        }
                      ], 
                      "type": "array"
                    }
                  }, 
                  "required": [
                    "consortiumOrPerson"
                  ], 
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
                      "required": [
                        "evidence", 
                        "id", 
                        "property", 
                        "type"
                      ], 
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
              "required": [
                "authorList", 
                "date", 
                "dbReference", 
                "first", 
                "last", 
                "name", 
                "title", 
                "type", 
                "volume"
              ], 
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
          "required": [
            "citation", 
            "evidence", 
            "key", 
            "scope"
          ], 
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
      "required": [
        "checksum", 
        "length", 
        "mass", 
        "modified", 
        "value", 
        "version"
      ], 
      "type": "object"
    }, 
    "version": {
      "type": "integer"
    }
  }, 
  "required": [
    "accession", 
    "comment", 
    "created", 
    "dataset", 
    "dbReference", 
    "evidence", 
    "feature", 
    "gene", 
    "geneLocation", 
    "keyword", 
    "modified", 
    "name", 
    "organism", 
    "organismHost", 
    "protein", 
    "proteinExistence", 
    "reference", 
    "sequence", 
    "version"
  ], 
  "type": "object"
}
```

Please, find below an example of a document stored in the gene collection. Tip: you can copy-paste the code below into a json editor to improve visualization (e.g. http://jsoneditoronline.org/):

```
{u'comment': [{u'text': {u'value': u'Product of a dubious gene prediction. Overlap the RAB4A locus.', u'evidence': []}, u'isoform': [], u'interactant': [], u'evidence': [], u'subcellularLocation': [], u'link': [], u'location': [], u'type': u'caution', u'event': []}], u'evidence': [], u'name': [u'HRES1_HUMAN'], u'organismHost': [], u'sequence': {u'checksum': u'2D5FF7717B0E22E2', u'modified': 846806400000L, u'value': u'MRCAHAPAPRTRYPTRAPSGPRPPSRSQAQTPPRSVPRLRPRHRHPQDPRSPGPAPRHRRPPRPDPRAPPARASYRRFRTWPSATSWERRRLSPGHRALARGPPARLGGEGPGAGDRRREGPDRSPRQPPVLPAAAAQPDSSSAQAPGPSTLRPAATARRKRRWATRGPAHPAFARAHGEAGAGRVRTSARAGSTCAGWALWRCALRWAERQVGALGAESRFP', u'length': 223, u'version': 1, u'mass': 24343}, u'created': 1202169600000L, u'geneLocation': [], u'accession': [u'P13985'], u'dbReference': [{u'property': [{u'type': u'protein sequence ID', u'value': u'CAA34646.1'}, {u'type': u'molecule type', u'value': u'Genomic_DNA'}], u'type': u'EMBL', u'id': u'X16660', u'evidence': []}, {u'property': [{u'type': u'entry name', u'value': u'S06705'}], u'type': u'PIR', u'id': u'S06705', u'evidence': []}, {u'property': [], u'type': u'PhosphoSite', u'id': u'P13985', u'evidence': []}, {u'property': [], u'type': u'DMDM', u'id': u'74739729', u'evidence': []}, {u'property': [], u'type': u'PRIDE', u'id': u'P13985', u'evidence': []}, {u'property': [], u'type': u'GeneCards', u'id': u'GC01U990083', u'evidence': []}, {u'property': [{u'type': u'gene designation', u'value': u'HRES1'}], u'type': u'HGNC', u'id': u'HGNC:5180', u'evidence': []}, {u'property': [{u'type': u'type', u'value': u'gene'}], u'type': u'MIM', u'id': u'143025', u'evidence': []}, {u'property': [], u'type': u'neXtProt', u'id': u'NX_P13985', u'evidence': []}, {u'property': [], u'type': u'Genevestigator', u'id': u'P13985', u'evidence': []}], u'feature': [{u'description': u'Putative HTLV-1-related endogenous sequence', u'variation': [], u'evidence': [], u'location': {u'begin': {u'status': u'certain', u'position': 1, u'evidence': []}, u'end': {u'status': u'certain', u'position': 223, u'evidence': []}}, u'type': u'chain', u'id': u'PRO_0000317386'}], u'version': 47, u'keyword': [{u'id': u'KW-0181', u'value': u'Complete proteome', u'evidence': []}, {u'id': u'KW-1185', u'value': u'Reference proteome', u'evidence': []}], u'modified': 1390348800000L, u'dataset': u'Swiss-Prot', u'protein': {u'domain': [], u'alternativeName': [{u'fullName': {u'value': u'p25', u'evidence': []}, u'shortName': [], u'ecNumber': []}], u'component': [], u'innName': [], u'cdAntigenName': [], u'recommendedName': {u'fullName': {u'value': u'Putative HTLV-1-related endogenous sequence', u'evidence': []}, u'shortName': [], u'ecNumber': []}, u'submittedName': []}, u'gene': [{u'name': [{u'type': u'primary', u'value': u'HRES1', u'evidence': []}]}], u'organism': {u'lineage': {u'taxon': [u'Eukaryota', u'Metazoa', u'Chordata', u'Craniata', u'Vertebrata', u'Euteleostomi', u'Mammalia', u'Eutheria', u'Euarchontoglires', u'Primates', u'Haplorrhini', u'Catarrhini', u'Hominidae', u'Homo']}, u'name': [{u'type': u'scientific', u'value': u'Homo sapiens'}, {u'type': u'common', u'value': u'Human'}], u'dbReference': [{u'property': [], u'type': u'NCBI Taxonomy', u'id': u'9606', u'evidence': []}], u'evidence': []}, u'reference': [{u'scope': [u'NUCLEOTIDE SEQUENCE [GENOMIC DNA]'], u'citation': {u'authorList': {u'consortiumOrPerson': [{u'name': u'Perl A.'}, {u'name': u'Rosenblatt J.D.'}, {u'name': u'Chen I.S.'}, {u'name': u'DiVincenzo J.P.'}, {u'name': u'Bever R.'}, {u'name': u'Poiesz B.J.'}, {u'name': u'Abraham G.N.'}]}, u'last': u'6854', u'name': u'Nucleic Acids Res.', u'title': u'Detection and cloning of new HTLV-related endogenous sequences in man.', u'dbReference': [{u'property': [], u'type': u'DOI', u'id': u'10.1093/nar/17.17.6841', u'evidence': []}, {u'property': [], u'type': u'PubMed', u'id': u'2780312', u'evidence': []}], u'volume': u'17', u'date': u'1989', u'type': u'journal article', u'first': u'6841'}, u'key': u'1', u'evidence': []}], u'proteinExistence': {u'type': u'uncertain'}}
```
# protein_functional_prediction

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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
              "type": "object"
            }
          }, 
          "required": [
            "A", 
            "C", 
            "D", 
            "E", 
            "F", 
            "G", 
            "H", 
            "I", 
            "K", 
            "L", 
            "M", 
            "N", 
            "P", 
            "Q", 
            "R", 
            "S", 
            "T", 
            "V", 
            "W", 
            "Y"
          ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
              "type": "object"
            }
          }, 
          "required": [
            "A", 
            "C", 
            "D", 
            "E", 
            "F", 
            "G", 
            "H", 
            "I", 
            "K", 
            "L", 
            "M", 
            "N", 
            "P", 
            "Q", 
            "R", 
            "S", 
            "T", 
            "V", 
            "W", 
            "Y"
          ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
              "type": "object"
            }
          }, 
          "required": [
            "A", 
            "C", 
            "D", 
            "E", 
            "F", 
            "G", 
            "H", 
            "I", 
            "K", 
            "L", 
            "M", 
            "N", 
            "P", 
            "Q", 
            "R", 
            "S", 
            "T", 
            "V", 
            "W", 
            "Y"
          ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
              "type": "object"
            }
          }, 
          "required": [
            "A", 
            "C", 
            "D", 
            "E", 
            "F", 
            "G", 
            "H", 
            "I", 
            "K", 
            "L", 
            "M", 
            "N", 
            "P", 
            "Q", 
            "R", 
            "S", 
            "T", 
            "V", 
            "W", 
            "Y"
          ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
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
              "required": [
                "pe", 
                "ps"
              ], 
              "type": "object"
            }
          }, 
          "required": [
            "A", 
            "C", 
            "D", 
            "E", 
            "F", 
            "G", 
            "H", 
            "I", 
            "K", 
            "L", 
            "M", 
            "N", 
            "P", 
            "Q", 
            "R", 
            "S", 
            "T", 
            "V", 
            "W", 
            "Y"
          ], 
          "type": "object"
        }
      }, 
      "required": [
        "1", 
        "2", 
        "3", 
        "4", 
        "5"
      ], 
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
  "required": [
    "aaPositions", 
    "checksum", 
    "size", 
    "transcriptId"
  ], 
  "type": "object"
}
```

Please, find below an example of a document stored in the gene collection. Tip: you can copy-paste the code below into a json editor to improve visualization (e.g. http://jsoneditoronline.org/):

```
{u'size': 5, u'checksum': u'bbac0f119ec291d3260463db5c0aa0d9', u'aaPositions': {u'1': {u'A': {u'ps': 0.644, u'pe': 1}, u'C': {u'ps': 0.963, u'pe': 0}, u'E': {u'ps': 0.669, u'pe': 1}, u'D': {u'ps': 0.898, u'pe': 1}, u'G': {u'ps': 0.792, u'pe': 1}, u'F': {u'ps': 0.887, u'pe': 1}, u'I': {u'ps': 0.78, u'pe': 1}, u'H': {u'ps': 0.951, u'pe': 0}, u'K': {u'ps': 0.472, u'pe': 1}, u'M': {u'ps': None, u'pe': None}, u'L': {u'ps': 0.415, u'pe': 2}, u'N': {u'ps': 0.794, u'pe': 1}, u'Q': {u'ps': 0.734, u'pe': 1}, u'P': {u'ps': 0.928, u'pe': 0}, u'S': {u'ps': 0.644, u'pe': 1}, u'R': {u'ps': 0.039, u'pe': 2}, u'T': {u'ps': 0.706, u'pe': 1}, u'W': {u'ps': 0.983, u'pe': 0}, u'V': {u'ps': 0.706, u'pe': 1}, u'Y': {u'ps': 0.928, u'pe': 0}}, u'3': {u'A': {u'ps': 0.659, u'pe': 1}, u'C': {u'ps': 0.975, u'pe': 0}, u'E': {u'ps': 0.808, u'pe': 1}, u'D': {u'ps': 0.853, u'pe': 1}, u'G': {u'ps': 0.792, u'pe': 1}, u'F': {u'ps': 0.827, u'pe': 1}, u'I': {u'ps': 0.906, u'pe': 1}, u'H': {u'ps': 0.936, u'pe': 0}, u'K': {u'ps': 0.808, u'pe': 1}, u'M': {u'ps': 0.976, u'pe': 0}, u'L': {u'ps': 0.685, u'pe': 1}, u'N': {u'ps': 0.923, u'pe': 0}, u'Q': {u'ps': 0.952, u'pe': 0}, u'P': {u'ps': 0.058, u'pe': 2}, u'S': {u'ps': None, u'pe': None}, u'R': {u'ps': 0.93, u'pe': 0}, u'T': {u'ps': 0.785, u'pe': 1}, u'W': {u'ps': 0.976, u'pe': 0}, u'V': {u'ps': 0.808, u'pe': 1}, u'Y': {u'ps': 0.096, u'pe': 2}}, u'2': {u'A': {u'ps': 0.994, u'pe': 0}, u'C': {u'ps': 0.999, u'pe': 0}, u'E': {u'ps': 0.999, u'pe': 0}, u'D': {u'ps': 0.999, u'pe': 0}, u'G': {u'ps': 0.998, u'pe': 0}, u'F': {u'ps': 0.998, u'pe': 0}, u'I': {u'ps': None, u'pe': None}, u'H': {u'ps': 0.999, u'pe': 0}, u'K': {u'ps': 0.999, u'pe': 0}, u'M': {u'ps': 0.999, u'pe': 0}, u'L': {u'ps': 0.986, u'pe': 0}, u'N': {u'ps': 0.999, u'pe': 0}, u'Q': {u'ps': 0.999, u'pe': 0}, u'P': {u'ps': 0.999, u'pe': 0}, u'S': {u'ps': 0.998, u'pe': 0}, u'R': {u'ps': 0.999, u'pe': 0}, u'T': {u'ps': 0.997, u'pe': 0}, u'W': {u'ps': 0.999, u'pe': 0}, u'V': {u'ps': 0.986, u'pe': 0}, u'Y': {u'ps': 0.999, u'pe': 0}}, u'5': {u'A': {u'ps': 0.792, u'pe': 1}, u'C': {u'ps': 0.982, u'pe': 0}, u'E': {u'ps': 0.976, u'pe': 0}, u'D': {u'ps': 0.976, u'pe': 0}, u'G': {u'ps': 0.965, u'pe': 0}, u'F': {u'ps': 0.904, u'pe': 1}, u'I': {u'ps': None, u'pe': None}, u'H': {u'ps': 0.982, u'pe': 0}, u'K': {u'ps': 0.949, u'pe': 0}, u'M': {u'ps': 0.951, u'pe': 0}, u'L': {u'ps': 0.078, u'pe': 2}, u'N': {u'ps': 0.975, u'pe': 0}, u'Q': {u'ps': 0.976, u'pe': 0}, u'P': {u'ps': 0.976, u'pe': 0}, u'S': {u'ps': 0.963, u'pe': 0}, u'R': {u'ps': 0.976, u'pe': 0}, u'T': {u'ps': 0.915, u'pe': 0}, u'W': {u'ps': 0.982, u'pe': 0}, u'V': {u'ps': 0.437, u'pe': 2}, u'Y': {u'ps': 0.976, u'pe': 0}}, u'4': {u'A': {u'ps': 0.955, u'pe': 0}, u'C': {u'ps': 0.99, u'pe': 0}, u'E': {u'ps': 0.981, u'pe': 0}, u'D': {u'ps': 0.987, u'pe': 0}, u'G': {u'ps': 0.972, u'pe': 0}, u'F': {u'ps': 0.78, u'pe': 1}, u'I': {u'ps': 0.972, u'pe': 0}, u'H': {u'ps': 0.987, u'pe': 0}, u'K': {u'ps': 0.981, u'pe': 0}, u'M': {u'ps': 0.99, u'pe': 0}, u'L': {u'ps': 0.889, u'pe': 1}, u'N': {u'ps': 0.987, u'pe': 0}, u'Q': {u'ps': 0.987, u'pe': 0}, u'P': {u'ps': 0.987, u'pe': 0}, u'S': {u'ps': 0.98, u'pe': 0}, u'R': {u'ps': 0.987, u'pe': 0}, u'T': {u'ps': 0.981, u'pe': 0}, u'W': {u'ps': 0.219, u'pe': 2}, u'V': {u'ps': 0.955, u'pe': 0}, u'Y': {u'ps': None, u'pe': None}}}, u'transcriptId': u'ENST00000430747'}
```
Collection: protein_protein_interaction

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
          "required": [
            "name", 
            "psimi"
          ], 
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
              "required": [
                "name", 
                "psimi"
              ], 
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
          "required": [
            "name", 
            "psimi"
          ], 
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
              "required": [
                "dbName", 
                "id"
              ], 
              "type": "object"
            }
          ], 
          "type": "array"
        }
      }, 
      "required": [
        "biologicalRole", 
        "dbName", 
        "id", 
        "moleculeType", 
        "xrefs"
      ], 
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
              "required": [
                "name", 
                "psimi"
              ], 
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
          "required": [
            "name", 
            "psimi"
          ], 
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
              "required": [
                "dbName", 
                "id"
              ], 
              "type": "object"
            }
          ], 
          "type": "array"
        }
      }, 
      "required": [
        "biologicalRole", 
        "dbName", 
        "id", 
        "moleculeType", 
        "xrefs"
      ], 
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
          "required": [
            "score", 
            "type"
          ], 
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
          "required": [
            "name", 
            "psimi"
          ], 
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
          "required": [
            "name", 
            "psimi"
          ], 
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
          "required": [
            "dbName", 
            "id"
          ], 
          "type": "object"
        }
      ], 
      "type": "array"
    }
  }, 
  "required": [
    "authors", 
    "detectionMethod", 
    "interactorA", 
    "interactorB", 
    "pubmed", 
    "score", 
    "source", 
    "status", 
    "type", 
    "xrefs"
  ], 
  "type": "object"
}
```

Please, find below an example of a document stored in the gene collection. Tip: you can copy-paste the code below into a json editor to improve visualization (e.g. http://jsoneditoronline.org/):

```
{u'status': u'curated', u'xrefs': [{u'id': u'MINT-5214823', u'dbName': u'mint'}, {u'id': u'EBI-495141', u'dbName': u'intact'}], u'detectionMethod': [{u'psimi': u'MI:0030', u'name': u'cross-linking study'}], u'pubmed': u'11717445', u'interactorA': {u'moleculeType': {u'psimi': u'MI:0326', u'name': u'protein'}, u'biologicalRole': [{u'psimi': u'MI:0499', u'name': u'unspecified role'}], u'xrefs': [{u'id': u'Q92851-3', u'dbName': u'uniprotkb'}, {u'id': u'EBI-495122', u'dbName': u'intact'}, {u'id': u'q92851-3', u'dbName': u'display_long'}, {u'id': u'10-C', u'dbName': u'isoform synonym'}, {u'id': u'CASP10', u'dbName': u'gene name'}, {u'id': u'CASP10', u'dbName': u'display_short'}, {u'id': u'MCH4', u'dbName': u'gene name synonym'}, {u'id': u'Apoptotic protease Mch-4', u'dbName': u'gene name synonym'}, {u'id': u'FAS-associated death domain protein interleukin-1B-converting enzyme 2', u'dbName': u'gene name synonym'}, {u'id': u'ICE-like apoptotic protease 4', u'dbName': u'gene name synonym'}, {u'description': u'caspa_human', u'id': u'EBI-495095', u'dbName': u'intact'}], u'id': u'Q92851-3', u'dbName': u'uniprotkb'}, u'interactorB': {u'moleculeType': {u'psimi': u'MI:0326', u'name': u'protein'}, u'biologicalRole': [{u'psimi': u'MI:0499', u'name': u'unspecified role'}], u'xrefs': [{u'id': u'Q92851-3', u'dbName': u'uniprotkb'}, {u'id': u'EBI-495122', u'dbName': u'intact'}, {u'id': u'q92851-3', u'dbName': u'display_long'}, {u'id': u'10-C', u'dbName': u'isoform synonym'}, {u'id': u'CASP10', u'dbName': u'gene name'}, {u'id': u'CASP10', u'dbName': u'display_short'}, {u'id': u'MCH4', u'dbName': u'gene name synonym'}, {u'id': u'Apoptotic protease Mch-4', u'dbName': u'gene name synonym'}, {u'id': u'FAS-associated death domain protein interleukin-1B-converting enzyme 2', u'dbName': u'gene name synonym'}, {u'id': u'ICE-like apoptotic protease 4', u'dbName': u'gene name synonym'}, {u'description': u'caspa_human', u'id': u'EBI-495095', u'dbName': u'intact'}], u'id': u'Q92851-3', u'dbName': u'uniprotkb'}, u'score': [{u'score': 0.4, u'type': u'intact-miscore'}], u'source': [{u'psimi': u'MI:0471', u'name': u'MINT'}], u'authors': [u'Wang et al. (2001)'], u'type': [{u'psimi': u'MI:0915', u'name': u'physical association'}]}
```
# regulatory_region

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
  "required": [
    "_chunkIds", 
    "alias", 
    "cellTypes", 
    "chromosome", 
    "chunkIds", 
    "end", 
    "featureClass", 
    "featureType", 
    "frame", 
    "name", 
    "score", 
    "source", 
    "start", 
    "strand"
  ], 
  "type": "object"
}
```

Please, find below an example of a document stored in the gene collection. Tip: you can copy-paste the code below into a json editor to improve visualization (e.g. http://jsoneditoronline.org/):

```
{u'alias': u'HUVEC_CTCF_ENCODE_Uw_SWEMBL_R015', u'featureType': u'TF_binding_site', u'chunkIds': [u'19_133_2k'], u'end': 267744, u'name': u'CTCF', u'start': 267159, u'frame': u'.', u'_chunkIds': [u'19_133_2k'], u'cellTypes': [u'HUVEC'], u'source': u'SWEmbl_R015', u'score': u'.', u'strand': u'.', u'featureClass': u'Transcription Factor', u'chromosome': u'19'}
```
# variation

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
          "required": [
            "alleleString", 
            "cdnaEnd", 
            "cdnaStart", 
            "cdsEnd", 
            "cdsStart", 
            "codonAlleleString", 
            "consequenceTypes", 
            "distanceToTranscript", 
            "hgvsGenomic", 
            "hgvsProtein", 
            "hgvsTranscript", 
            "peptideAlleleString", 
            "polyphenPrediction", 
            "polyphenScore", 
            "siftPrediction", 
            "siftScore", 
            "somatic", 
            "transcriptId", 
            "translationEnd", 
            "translationStart"
          ], 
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
          "required": [
            "crossReference", 
            "dataBase", 
            "version"
          ], 
          "type": "object"
        }
      ], 
      "type": "array"
    }
  }, 
  "required": [
    "alleleString", 
    "alternate", 
    "ancestralAllele", 
    "chromosome", 
    "chunkIds", 
    "consequenceTypes", 
    "displayConsequenceType", 
    "end", 
    "evidence", 
    "id", 
    "minorAllele", 
    "minorAlleleFreq", 
    "phenotype", 
    "populationFrequencies", 
    "reference", 
    "samples", 
    "start", 
    "strand", 
    "transcriptVariations", 
    "type", 
    "validationStatus", 
    "xrefs"
  ], 
  "type": "object"
}
```

Please, find below an example of a document stored in the gene collection. Tip: you can copy-paste the code below into a json editor to improve visualization (e.g. http://jsoneditoronline.org/):

```
{u'reference': u'A', u'validationStatus': u'', u'evidence': u'Multiple_observations', u'populationFrequencies': [], u'displayConsequenceType': u'intron_variant', u'id': u'rs600183', u'chromosome': u'HSCHR19LRC_PGF2_CTG1', u'end': 54989681, u'alternate': u'G', u'minorAllele': u'', u'start': 54989681, u'consequenceTypes': [u'intron_variant'], u'phenotype': None, u'samples': None, u'type': u'SNV', u'xrefs': [{u'crossReference': u'rs2364439', u'version': u'138', u'dataBase': u'Archive dbSNP'}], u'ancestralAllele': u'', u'alleleString': u'A/G', u'strand': u'1', u'chunkIds': [u'HSCHR19LRC_PGF2_CTG1_10997_5k'], u'transcriptVariations': [{u'siftScore': 0.0, u'cdnaStart': 0, u'codonAlleleString': u'', u'transcriptId': u'ENST00000576413', u'translationStart': 0, u'hgvsProtein': u'', u'cdsEnd': 0, u'cdnaEnd': 0, u'somatic': u'0', u'distanceToTranscript': 10278, u'consequenceTypes': [u'intron_variant'], u'peptideAlleleString': u'', u'translationEnd': 0, u'cdsStart': 0, u'polyphenPrediction': u'', u'hgvsTranscript': u'ENST00000576413.1:c.35-4618G>A', u'hgvsGenomic': u'', u'alleleString': u'G/A', u'polyphenScore': 0.0, u'siftPrediction': u''}, {u'siftScore': 0.0, u'cdnaStart': 0, u'codonAlleleString': u'', u'transcriptId': u'ENST00000573202', u'translationStart': 0, u'hgvsProtein': u'', u'cdsEnd': 0, u'cdnaEnd': 0, u'somatic': u'0', u'distanceToTranscript': 9986, u'consequenceTypes': [u'intron_variant'], u'peptideAlleleString': u'', u'translationEnd': 0, u'cdsStart': 0, u'polyphenPrediction': u'', u'hgvsTranscript': u'ENST00000573202.1:c.356-7090G>A', u'hgvsGenomic': u'', u'alleleString': u'G/A', u'polyphenScore': 0.0, u'siftPrediction': u''}, {u'siftScore': 0.0, u'cdnaStart': 0, u'codonAlleleString': u'', u'transcriptId': u'ENST00000575687', u'translationStart': 0, u'hgvsProtein': u'', u'cdsEnd': 0, u'cdnaEnd': 0, u'somatic': u'0', u'distanceToTranscript': 1768, u'consequenceTypes': [u'intron_variant'], u'peptideAlleleString': u'', u'translationEnd': 0, u'cdsStart': 0, u'polyphenPrediction': u'', u'hgvsTranscript': u'ENST00000575687.2:c.929-482G>A', u'hgvsGenomic': u'', u'alleleString': u'G/A', u'polyphenScore': 0.0, u'siftPrediction': u''}, {u'siftScore': 0.0, u'cdnaStart': 0, u'codonAlleleString': u'', u'transcriptId': u'ENST00000572500', u'translationStart': 0, u'hgvsProtein': u'', u'cdsEnd': 0, u'cdnaEnd': 0, u'somatic': u'0', u'distanceToTranscript': 1768, u'consequenceTypes': [u'intron_variant'], u'peptideAlleleString': u'', u'translationEnd': 0, u'cdsStart': 0, u'polyphenPrediction': u'', u'hgvsTranscript': u'ENST00000572500.2:c.*296-482G>A', u'hgvsGenomic': u'', u'alleleString': u'G/A', u'polyphenScore': 0.0, u'siftPrediction': u''}], u'minorAlleleFreq': u''}
```
# clinical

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
  "required": [
    "accessionNumber", 
    "age", 
    "alternate", 
    "chromosome", 
    "comments", 
    "end", 
    "geneCDSLength", 
    "geneName", 
    "genomeWideScreen", 
    "hgncId", 
    "histologySubtype", 
    "idSample", 
    "idStudy", 
    "id_tumour", 
    "mutationAA", 
    "mutationCDS", 
    "mutationDescription", 
    "mutationGRCh37GenomePosition", 
    "mutationGRCh37Strand", 
    "mutationID", 
    "mutationSomaticStatus", 
    "mutationZygosity", 
    "primaryHistology", 
    "primarySite", 
    "reference", 
    "sampleName", 
    "sampleSource", 
    "siteSubtype", 
    "snp", 
    "start", 
    "tumourOrigin"
  ], 
  "type": "object"
}
```

Please, find below an example of a document stored in the gene collection. Tip: you can copy-paste the code below into a json editor to improve visualization (e.g. http://jsoneditoronline.org/):

```
{u'histologySubtype': u'adenocarcinoma', u'reference': u'A', u'mutationGRCh37Strand': u'-', u'comments': u'Stage:IIA', u'hgncId': u'11548', u'sampleSource': u'NS', u'chromosome': u'X', u'geneName': u'TAF7L', u'end': 100531072, u'alternate': u'G', u'tumourOrigin': u'NS', u'id_tumour': u'1566056', u'start': 100531072, u'primarySite': u'large_intestine', u'siteSubtype': u'colon', u'geneCDSLength': 1389, u'genomeWideScreen': u'y', u'primaryHistology': u'carcinoma', u'mutationGRCh37GenomePosition': u'23:100531072-100531072', u'idStudy': 376, u'sampleName': u'TCGA-D5-6930-01', u'mutationCDS': u'c.1200A>G', u'snp': False, u'age': 67.0, u'idSample': u'1651269', u'accessionNumber': u'ENST00000372907', u'mutationAA': u'p.K400K', u'mutationDescription': u'Substitution - coding silent', u'mutationSomaticStatus': u'Reported in another cancer sample as somatic', u'mutationID': u'25490', u'mutationZygosity': u'het'}
```



