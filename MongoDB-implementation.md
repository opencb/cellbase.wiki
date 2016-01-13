### (Under construction)

***

* [Gene](MongoDB-implementation#gene)
* [Genome Info](MongoDB-implementation#genome-info)

***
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


# Gene
Contains gene core annotation (chromosome, start, end, transcripts, exons, etc.), but also data regarding gene-drug interactions, gene expression, etc.

```
{
  "$schema": "http://json-schema.org/draft-04/schema#",
  "id": "gene",
  "type": "object",
  "properties": {
    "id": {
      "id": "id",
      "type": "string"
    },
    "name": {
      "id": "name",
      "type": "string"
    },
    "biotype": {
      "id": "biotype",
      "type": "string"
    },
    "status": {
      "id": "status",
      "type": "string"
    },
    "chromosome": {
      "id": "chromosome",
      "type": "string"
    },
    "start": {
      "id": "start",
      "type": "integer"
    },
    "end": {
      "id": "end",
      "type": "integer"
    },
    "strand": {
      "id": "strand",
      "type": "string"
    },
    "source": {
      "id": "source",
      "type": "string"
    },
    "description": {
      "id": "description",
      "type": "string"
    },
    "transcripts": {
      "id": "transcripts",
      "type": "array",
      "items": {
        "id": "3",
        "type": "object",
        "properties": {
          "id": {
            "id": "id",
            "type": "string"
          },
          "name": {
            "id": "name",
            "type": "string"
          },
          "biotype": {
            "id": "biotype",
            "type": "string"
          },
          "status": {
            "id": "status",
            "type": "string"
          },
          "chromosome": {
            "id": "chromosome",
            "type": "string"
          },
          "start": {
            "id": "start",
            "type": "integer"
          },
          "end": {
            "id": "end",
            "type": "integer"
          },
          "strand": {
            "id": "strand",
            "type": "string"
          },
          "cDnaSequence": {
            "id": "cDnaSequence",
            "type": "string"
          },
          "xrefs": {
            "id": "xrefs",
            "type": "array",
            "items": {
              "id": "26",
              "type": "object",
              "properties": {
                "id": {
                  "id": "id",
                  "type": "string"
                },
                "dbName": {
                  "id": "dbName",
                  "type": "string"
                },
                "dbDisplayName": {
                  "id": "dbDisplayName",
                  "type": "string"
                }
              }
            },
            "additionalItems": false
          },
          "exons": {
            "id": "exons",
            "type": "array",
            "items": {
              "id": "5",
              "type": "object",
              "properties": {
                "id": {
                  "id": "id",
                  "type": "string"
                },
                "chromosome": {
                  "id": "chromosome",
                  "type": "string"
                },
                "start": {
                  "id": "start",
                  "type": "integer"
                },
                "end": {
                  "id": "end",
                  "type": "integer"
                },
                "strand": {
                  "id": "strand",
                  "type": "string"
                },
                "phase": {
                  "id": "phase",
                  "type": "integer"
                },
                "exonNumber": {
                  "id": "exonNumber",
                  "type": "integer"
                },
                "sequence": {
                  "id": "sequence",
                  "type": "string"
                }
              }
            },
            "additionalItems": false
          }
        }
      },
      "additionalItems": false
    },
    "annotation": {
      "id": "annotation",
      "type": "object",
      "properties": {
        "expression": {
          "id": "expression",
          "type": "array",
          "items": {
            "id": "24",
            "type": "object",
            "properties": {
              "geneName": {
                "id": "geneName",
                "type": "string"
              },
              "experimentalFactor": {
                "id": "experimentalFactor",
                "type": "string"
              },
              "factorValue": {
                "id": "factorValue",
                "type": "string"
              },
              "experimentId": {
                "id": "experimentId",
                "type": "string"
              },
              "technologyPlatform": {
                "id": "technologyPlatform",
                "type": "string"
              },
              "expression": {
                "id": "expression",
                "type": "string"
              },
              "pvalue": {
                "id": "pvalue",
                "type": "number"
              }
            }
          },
          "additionalItems": false
        }
      }
    },
    "_chunkIds": {
      "id": "_chunkIds",
      "type": "array",
      "items": {
        "id": "0",
        "type": "string"
      },
      "additionalItems": false
    }
  }
}
```

Please, find below an example of a document stored in the _gene_ collection. Tip: you can copy-paste the code below into a json editor to improve visualization (e.g. http://jsoneditoronline.org/):

```
{"id" : "ENSG00000223972", "name" : "DDX11L1", "biotype" : "pseudogene", "status" : "KNOWN", "chromosome" : "1", "start" : 11869, "end" : 14412, "strand" : "+", "source" : "Ensembl", "description" : "DEAD/H (Asp-Glu-Ala-Asp/His) box helicase 11 like 1 [Source:HGNC Symbol;Acc:HGNC:37102]", "transcripts" : [ { "id" : "ENST00000456328", "name" : "DDX11L1-002", "biotype" : "processed_transcript", "status" : "KNOWN", "chromosome" : "1", "start" : 11869, "end" : 14409, "strand" : "+", "cDnaSequence" : "GTTAACTTGCCGTCAGCCTTTTCTTTGACCTCTTCTTTCTGTTCATGTGTATTTGCTGTCTCTTAGCCCAGACTTCCCGTGTCCTTTCCACCGGGCCTTTGAGAGGTCACAGGGTCTTGATGCTGTGGTCTTCATCTGCAGGTGTCTGACTTCCAGCAACTGCTGGCCTGTGCCAGGGTGCAAGCTGAGCACTGGAGTGGAGTTTTCCTGTGGAGAGGAGCCATGCCTAGAGTGGGATGGGCCATTGTTCATCTTCTGGCCCCTGTTGTCTGCATGTAACTTAATACCACAACCAGGCATAGGGGAAAGATTGGAGGAAAGATGAGTGAGAGCATCAACTTCTCTCACAACCTAGGCCAGTGTGTGGTGATGCCAGGCATGCCCTTCCCCAGCATCAGGTCTCCAGAGCTGCAGAAGACGACGGCCGACTTGGATCACACTCTTGTGAGTGTCCCCAGTGTTGCAGAGGCAGGGCCATCAGGCACCAAAGGGATTCTGCCAGCATAGTGCTCCTGGACCAGTGATACACCCGGCACCCTGTCCTGGACACGCTGTTGGCCTGGATCTGAGCCCTGGTGGAGGTCAAAGCCACCTTTGGTTCTGCCATTGCTGCTGTGTGGAAGTTCACTCCTGCCTTTTCCTTTCCCTAGAGCCTCCACCACCCCGAGATCACATTTCTCACTGCCTTTTGTCTGCCCAGTTTCACCAGAAGTAGGCCTCTTCCTGACAGGCAGCTGCACCACTGCCTGGCGCTGTGCCCTTCCTTTGCTCTGCCCGCTGGAGACGGTGTTTGTCATGGGCCTGGTCTGCAGGGATCCTGCTACAAAGGTGAAACCCAGGAGAGTGTGGAGTCCAGAGTGTTGCCAGGACCCAGGCACAGGCATTAGTGCCCGTTGGAGAAAACAGGGGAATCCCGAAGAAATGGTGGGTCCTGGCCATCCGTGAGATCTTCCCAGGGCAGCTCCCCTCTGTGGAATCCAATCTGTCTTCCATCCTGCGTGGCCGAGGGCCAGGCTTCTCACTGGGCCTCTGCAGGAGGCTGCCATTTGTCCTGCCCACCTTCTTAGAAGCGAGACGGAGCAGACCCATCTGCTACTGCCCTTTCTATAATAACTAAAGTTAGCTGCCCTGGACTATTCACCCCCTAGTCTCAATTTAAGAAGATCCCCATGGCCACAGGGCCCCTGCCTGGGGGCTTGTCACCTCCCCCACCTTCTTCCTGAGTCATTCCTGCAGCCTTGCTCCCTAACCTGCCCCACAGCCTTGCCTGGATTTCTATCTCCCTGGCTTGGTGCCAGTTCCTCCAAGTCGATGGCACCTCCCTCCCTCTCAACCACTTGAGCAAACTCCAAGACATCTTCTACCCCAACACCAGCAATTGTGCCAAGGGCCATTAGGCTCTCAGCATGACTATTTTTAGAGACCCCGTGTCTGTCACTGAAACCTTTTTTGTGGGAGACTATTCCTCCCATCTGCAACAGCTGCCCCTGCTGACTGCCCTTCTCTCCTCCCTCTCATCCCAGAGAAACAGGTCAGCTGGGAGCTTCTGCCCCCACTGCCTAGGGACCAACAGGGGCAGGAGGCAGTCACTGACCCCGAGACGTTTGCATCCTGCACAGCTAGAGATCCTTTATTAAAAGCACACTGTTGGTTTCTG", "xrefs" : [ { "id" : "ENSG00000223972", "dbName" : "ensembl_gene", "dbDisplayName" : "Ensembl gene" }, { "id" : "OTTHUMG00000000961", "dbName" : "vega_gene", "dbDisplayName" : "Vega gene" }, { "id" : "DDX11L1", "dbName" : "vega_gene", "dbDisplayName" : "Vega gene" }, { "id" : "OTTHUMG00000000961", "dbName" : "havana_gene", "dbDisplayName" : "Havana gene" }, { "id" : "ENSG00000223972", "dbName" : "expression_atlas", "dbDisplayName" : "Expression Atlas" }, { "id" : "DDX11L2", "dbName" : "entrezgene", "dbDisplayName" : "EntrezGene" }, { "id" : "DDX11L16", "dbName" : "entrezgene", "dbDisplayName" : "EntrezGene" }, { "id" : "DDX11L1", "dbName" : "entrezgene", "dbDisplayName" : "EntrezGene" }, { "id" : "DDX11L5", "dbName" : "entrezgene", "dbDisplayName" : "EntrezGene" }, { "id" : "DDX11L1", "dbName" : "hgnc_symbol", "dbDisplayName" : "HGNC Symbol" }, { "id" : "Hs.714157", "dbName" : "unigene", "dbDisplayName" : "UniGene" }, { "id" : "Hs.740212", "dbName" : "unigene", "dbDisplayName" : "UniGene" }, { "id" : "DDX11L2", "dbName" : "wikigene", "dbDisplayName" : "WikiGene" }, { "id" : "DDX11L16", "dbName" : "wikigene", "dbDisplayName" : "WikiGene" }, { "id" : "DDX11L1", "dbName" : "wikigene", "dbDisplayName" : "WikiGene" }, { "id" : "DDX11L5", "dbName" : "wikigene", "dbDisplayName" : "WikiGene" }, { "id" : "ENST00000456328", "dbName" : "ensembl_transcript", "dbDisplayName" : "Ensembl transcript" }, { "id" : "NR_024005.2", "dbName" : "refseq_ncrna", "dbDisplayName" : "RefSeq ncRNA" }, { "id" : "NR_024005", "dbName" : "refseq_ncrna", "dbDisplayName" : "RefSeq ncRNA" }, { "id" : "NR_046018.2", "dbName" : "refseq_ncrna", "dbDisplayName" : "RefSeq ncRNA" }, { "id" : "NR_046018", "dbName" : "refseq_ncrna", "dbDisplayName" : "RefSeq ncRNA" }, { "id" : "NR_051986.1", "dbName" : "refseq_ncrna", "dbDisplayName" : "RefSeq ncRNA" }, { "id" : "NR_051986", "dbName" : "refseq_ncrna", "dbDisplayName" : "RefSeq ncRNA" }, { "id" : "NR_110561.1", "dbName" : "refseq_ncrna", "dbDisplayName" : "RefSeq ncRNA" }, { "id" : "NR_110561", "dbName" : "refseq_ncrna", "dbDisplayName" : "RefSeq ncRNA" }, { "id" : "DDX11L1-002", "dbName" : "vega_transcript", "dbDisplayName" : "Vega transcript" }, { "id" : "OTTHUMT00000362751", "dbName" : "vega_transcript", "dbDisplayName" : "Vega transcript" }, { "id" : "uc001aaa.3", "dbName" : "ucsc_stable_id", "dbDisplayName" : "UCSC Stable ID" }, { "id" : "uc001aaa", "dbName" : "ucsc_stable_id", "dbDisplayName" : "UCSC Stable ID" }, { "id" : "DDX11L1-002", "dbName" : "hgnc_transcript_name", "dbDisplayName" : "HGNC transcript name" }, { "id" : "OTTHUMT00000362751", "dbName" : "havana_transcript", "dbDisplayName" : "Havana transcript" }, { "id" : "223777_at", "dbName" : "hg_u133b", "dbDisplayName" : "HG-U133B" }, { "id" : "223777_at", "dbName" : "hg_u133_plus_2", "dbDisplayName" : "HG-U133_Plus_2" }, { "id" : "g13477210_3p_at", "dbName" : "u133_x3p", "dbDisplayName" : "U133_X3P" }, { "id" : "48336_at", "dbName" : "hg_u95b", "dbDisplayName" : "HG-U95B" } ], "exons" : [ { "id" : "ENSE00002234944", "chromosome" : "1", "start" : 11869, "end" : 12227, "strand" : "+", "phase" : -1, "exonNumber" : 1, "sequence" : "GTTAACTTGCCGTCAGCCTTTTCTTTGACCTCTTCTTTCTGTTCATGTGTATTTGCTGTCTCTTAGCCCAGACTTCCCGTGTCCTTTCCACCGGGCCTTTGAGAGGTCACAGGGTCTTGATGCTGTGGTCTTCATCTGCAGGTGTCTGACTTCCAGCAACTGCTGGCCTGTGCCAGGGTGCAAGCTGAGCACTGGAGTGGAGTTTTCCTGTGGAGAGGAGCCATGCCTAGAGTGGGATGGGCCATTGTTCATCTTCTGGCCCCTGTTGTCTGCATGTAACTTAATACCACAACCAGGCATAGGGGAAAGATTGGAGGAAAGATGAGTGAGAGCATCAACTTCTCTCACAACCTAGGCCA" }, { "id" : "ENSE00003582793", "chromosome" : "1", "start" : 12613, "end" : 12721, "strand" : "+", "phase" : -1, "exonNumber" : 2, "sequence" : "GTGTGTGGTGATGCCAGGCATGCCCTTCCCCAGCATCAGGTCTCCAGAGCTGCAGAAGACGACGGCCGACTTGGATCACACTCTTGTGAGTGTCCCCAGTGTTGCAGAG" }, { "id" : "ENSE00002312635", "chromosome" : "1", "start" : 13221, "end" : 14409, "strand" : "+", "phase" : -1, "exonNumber" : 3, "sequence" : "GCAGGGCCATCAGGCACCAAAGGGATTCTGCCAGCATAGTGCTCCTGGACCAGTGATACACCCGGCACCCTGTCCTGGACACGCTGTTGGCCTGGATCTGAGCCCTGGTGGAGGTCAAAGCCACCTTTGGTTCTGCCATTGCTGCTGTGTGGAAGTTCACTCCTGCCTTTTCCTTTCCCTAGAGCCTCCACCACCCCGAGATCACATTTCTCACTGCCTTTTGTCTGCCCAGTTTCACCAGAAGTAGGCCTCTTCCTGACAGGCAGCTGCACCACTGCCTGGCGCTGTGCCCTTCCTTTGCTCTGCCCGCTGGAGACGGTGTTTGTCATGGGCCTGGTCTGCAGGGATCCTGCTACAAAGGTGAAACCCAGGAGAGTGTGGAGTCCAGAGTGTTGCCAGGACCCAGGCACAGGCATTAGTGCCCGTTGGAGAAAACAGGGGAATCCCGAAGAAATGGTGGGTCCTGGCCATCCGTGAGATCTTCCCAGGGCAGCTCCCCTCTGTGGAATCCAATCTGTCTTCCATCCTGCGTGGCCGAGGGCCAGGCTTCTCACTGGGCCTCTGCAGGAGGCTGCCATTTGTCCTGCCCACCTTCTTAGAAGCGAGACGGAGCAGACCCATCTGCTACTGCCCTTTCTATAATAACTAAAGTTAGCTGCCCTGGACTATTCACCCCCTAGTCTCAATTTAAGAAGATCCCCATGGCCACAGGGCCCCTGCCTGGGGGCTTGTCACCTCCCCCACCTTCTTCCTGAGTCATTCCTGCAGCCTTGCTCCCTAACCTGCCCCACAGCCTTGCCTGGATTTCTATCTCCCTGGCTTGGTGCCAGTTCCTCCAAGTCGATGGCACCTCCCTCCCTCTCAACCACTTGAGCAAACTCCAAGACATCTTCTACCCCAACACCAGCAATTGTGCCAAGGGCCATTAGGCTCTCAGCATGACTATTTTTAGAGACCCCGTGTCTGTCACTGAAACCTTTTTTGTGGGAGACTATTCCTCCCATCTGCAACAGCTGCCCCTGCTGACTGCCCTTCTCTCCTCCCTCTCATCCCAGAGAAACAGGTCAGCTGGGAGCTTCTGCCCCCACTGCCTAGGGACCAACAGGGGCAGGAGGCAGTCACTGACCCCGAGACGTTTGCATCCTGCACAGCTAGAGATCCTTTATTAAAAGCACACTGTTGGTTTCTG" } ], "annotationFlags" : [ "basic" ] }, { "id" : "ENST00000515242", "name" : "DDX11L1-201", "biotype" : "transcribed_unprocessed_pseudogene", "status" : "KNOWN", "chromosome" : "1", "start" : 11872, "end" : 14412, "strand" : "+", "cDnaSequence" : "AACTTGCCGTCAGCCTTTTCTTTGACCTCTTCTTTCTGTTCATGTGTATTTGCTGTCTCTTAGCCCAGACTTCCCGTGTCCTTTCCACCGGGCCTTTGAGAGGTCACAGGGTCTTGATGCTGTGGTCTTCATCTGCAGGTGTCTGACTTCCAGCAACTGCTGGCCTGTGCCAGGGTGCAAGCTGAGCACTGGAGTGGAGTTTTCCTGTGGAGAGGAGCCATGCCTAGAGTGGGATGGGCCATTGTTCATCTTCTGGCCCCTGTTGTCTGCATGTAACTTAATACCACAACCAGGCATAGGGGAAAGATTGGAGGAAAGATGAGTGAGAGCATCAACTTCTCTCACAACCTAGGCCAGTGTGTGGTGATGCCAGGCATGCCCTTCCCCAGCATCAGGTCTCCAGAGCTGCAGAAGACGACGGCCGACTTGGATCACACTCTTGTGAGTGTCCCCAGTGTTGCAGAGGGCCATCAGGCACCAAAGGGATTCTGCCAGCATAGTGCTCCTGGACCAGTGATACACCCGGCACCCTGTCCTGGACACGCTGTTGGCCTGGATCTGAGCCCTGGTGGAGGTCAAAGCCACCTTTGGTTCTGCCATTGCTGCTGTGTGGAAGTTCACTCCTGCCTTTTCCTTTCCCTAGAGCCTCCACCACCCCGAGATCACATTTCTCACTGCCTTTTGTCTGCCCAGTTTCACCAGAAGTAGGCCTCTTCCTGACAGGCAGCTGCACCACTGCCTGGCGCTGTGCCCTTCCTTTGCTCTGCCCGCTGGAGACGGTGTTTGTCATGGGCCTGGTCTGCAGGGATCCTGCTACAAAGGTGAAACCCAGGAGAGTGTGGAGTCCAGAGTGTTGCCAGGACCCAGGCACAGGCATTAGTGCCCGTTGGAGAAAACAGGGGAATCCCGAAGAAATGGTGGGTCCTGGCCATCCGTGAGATCTTCCCAGGGCAGCTCCCCTCTGTGGAATCCAATCTGTCTTCCATCCTGCGTGGCCGAGGGCCAGGCTTCTCACTGGGCCTCTGCAGGAGGCTGCCATTTGTCCTGCCCACCTTCTTAGAAGCGAGACGGAGCAGACCCATCTGCTACTGCCCTTTCTATAATAACTAAAGTTAGCTGCCCTGGACTATTCACCCCCTAGTCTCAATTTAAGAAGATCCCCATGGCCACAGGGCCCCTGCCTGGGGGCTTGTCACCTCCCCCACCTTCTTCCTGAGTCATTCCTGCAGCCTTGCTCCCTAACCTGCCCCACAGCCTTGCCTGGATTTCTATCTCCCTGGCTTGGTGCCAGTTCCTCCAAGTCGATGGCACCTCCCTCCCTCTCAACCACTTGAGCAAACTCCAAGACATCTTCTACCCCAACACCAGCAATTGTGCCAAGGGCCATTAGGCTCTCAGCATGACTATTTTTAGAGACCCCGTGTCTGTCACTGAAACCTTTTTTGTGGGAGACTATTCCTCCCATCTGCAACAGCTGCCCCTGCTGACTGCCCTTCTCTCCTCCCTCTCATCCCAGAGAAACAGGTCAGCTGGGAGCTTCTGCCCCCACTGCCTAGGGACCAACAGGGGCAGGAGGCAGTCACTGACCCCGAGACGTTTGCATCCTGCACAGCTAGAGATCCTTTATTAAAAGCACACTGTTGGTTTCTGCTC", "exons" : [ { "id" : "ENSE00002234632", "chromosome" : "1", "start" : 11872, "end" : 12227, "strand" : "+", "phase" : -1, "exonNumber" : 1, "sequence" : "AACTTGCCGTCAGCCTTTTCTTTGACCTCTTCTTTCTGTTCATGTGTATTTGCTGTCTCTTAGCCCAGACTTCCCGTGTCCTTTCCACCGGGCCTTTGAGAGGTCACAGGGTCTTGATGCTGTGGTCTTCATCTGCAGGTGTCTGACTTCCAGCAACTGCTGGCCTGTGCCAGGGTGCAAGCTGAGCACTGGAGTGGAGTTTTCCTGTGGAGAGGAGCCATGCCTAGAGTGGGATGGGCCATTGTTCATCTTCTGGCCCCTGTTGTCTGCATGTAACTTAATACCACAACCAGGCATAGGGGAAAGATTGGAGGAAAGATGAGTGAGAGCATCAACTTCTCTCACAACCTAGGCCA" }, { "id" : "ENSE00003608237", "chromosome" : "1", "start" : 12613, "end" : 12721, "strand" : "+", "phase" : -1, "exonNumber" : 2, "sequence" : "GTGTGTGGTGATGCCAGGCATGCCCTTCCCCAGCATCAGGTCTCCAGAGCTGCAGAAGACGACGGCCGACTTGGATCACACTCTTGTGAGTGTCCCCAGTGTTGCAGAG" }, { "id" : "ENSE00002306041", "chromosome" : "1", "start" : 13225, "end" : 14412, "strand" : "+", "phase" : -1, "exonNumber" : 3, "sequence" : "GGCCATCAGGCACCAAAGGGATTCTGCCAGCATAGTGCTCCTGGACCAGTGATACACCCGGCACCCTGTCCTGGACACGCTGTTGGCCTGGATCTGAGCCCTGGTGGAGGTCAAAGCCACCTTTGGTTCTGCCATTGCTGCTGTGTGGAAGTTCACTCCTGCCTTTTCCTTTCCCTAGAGCCTCCACCACCCCGAGATCACATTTCTCACTGCCTTTTGTCTGCCCAGTTTCACCAGAAGTAGGCCTCTTCCTGACAGGCAGCTGCACCACTGCCTGGCGCTGTGCCCTTCCTTTGCTCTGCCCGCTGGAGACGGTGTTTGTCATGGGCCTGGTCTGCAGGGATCCTGCTACAAAGGTGAAACCCAGGAGAGTGTGGAGTCCAGAGTGTTGCCAGGACCCAGGCACAGGCATTAGTGCCCGTTGGAGAAAACAGGGGAATCCCGAAGAAATGGTGGGTCCTGGCCATCCGTGAGATCTTCCCAGGGCAGCTCCCCTCTGTGGAATCCAATCTGTCTTCCATCCTGCGTGGCCGAGGGCCAGGCTTCTCACTGGGCCTCTGCAGGAGGCTGCCATTTGTCCTGCCCACCTTCTTAGAAGCGAGACGGAGCAGACCCATCTGCTACTGCCCTTTCTATAATAACTAAAGTTAGCTGCCCTGGACTATTCACCCCCTAGTCTCAATTTAAGAAGATCCCCATGGCCACAGGGCCCCTGCCTGGGGGCTTGTCACCTCCCCCACCTTCTTCCTGAGTCATTCCTGCAGCCTTGCTCCCTAACCTGCCCCACAGCCTTGCCTGGATTTCTATCTCCCTGGCTTGGTGCCAGTTCCTCCAAGTCGATGGCACCTCCCTCCCTCTCAACCACTTGAGCAAACTCCAAGACATCTTCTACCCCAACACCAGCAATTGTGCCAAGGGCCATTAGGCTCTCAGCATGACTATTTTTAGAGACCCCGTGTCTGTCACTGAAACCTTTTTTGTGGGAGACTATTCCTCCCATCTGCAACAGCTGCCCCTGCTGACTGCCCTTCTCTCCTCCCTCTCATCCCAGAGAAACAGGTCAGCTGGGAGCTTCTGCCCCCACTGCCTAGGGACCAACAGGGGCAGGAGGCAGTCACTGACCCCGAGACGTTTGCATCCTGCACAGCTAGAGATCCTTTATTAAAAGCACACTGTTGGTTTCTGCTC" } ] }, { "id" : "ENST00000518655", "name" : "DDX11L1-202", "biotype" : "transcribed_unprocessed_pseudogene", "status" : "KNOWN", "chromosome" : "1", "start" : 11874, "end" : 14409, "strand" : "+", "cDnaSequence" : "CTTGCCGTCAGCCTTTTCTTTGACCTCTTCTTTCTGTTCATGTGTATTTGCTGTCTCTTAGCCCAGACTTCCCGTGTCCTTTCCACCGGGCCTTTGAGAGGTCACAGGGTCTTGATGCTGTGGTCTTCATCTGCAGGTGTCTGACTTCCAGCAACTGCTGGCCTGTGCCAGGGTGCAAGCTGAGCACTGGAGTGGAGTTTTCCTGTGGAGAGGAGCCATGCCTAGAGTGGGATGGGCCATTGTTCATCTTCTGGCCCCTGTTGTCTGCATGTAACTTAATACCACAACCAGGCATAGGGGAAAGATTGGAGGAAAGATGAGTGAGAGCATCAACTTCTCTCACAACCTAGGCCAGCTCCTGTCTCCCCCCAGGTGTGTGGTGATGCCAGGCATGCCCTTCCCCAGCATCAGGTCTCCAGAGCTGCAGAAGACGACGGCCGACTTGGATCACACTCTTGTGAGTGTCCCCAGTGTTGCAGAGAGCCTCCACCACCCCGAGATCACATTTCTCACTGCCTTTTGTCTGCCCAGTTTCACCAGAAGTAGGCCTCTTCCTGACAGGCAGCTGCACCACTGCCTGGCGCTGTGCCCTTCCTTTGCTCTGCCCGCTGGAGACGGTGTTTGTCATGGGCCTGGTCTGCAGGGATCCTGCTACAAAGGTGAAACCCAGGAGAGTGTGGAGTCCAGAGTGTTGCCAGGACCCAGGCACAGGCATTAGTGCCCGTTGGAGAAAAGAATCCCGAAGAAATGGTGGGTCCTGGCCATCCGTGAGATCTTCCCAGGGCAGCTCCCCTCTGTGGAATCCAATCTGTCTTCCATCCTGCGTGGCCGAGGGCCAGGCTTCTCACTGGGCCTCTGCAGGAGGCTGCCATTTGTCCTGCCCACCTTCTTAGAAGCGAGACGGAGCAGACCCATCTGCTACTGCCCTTTCTATAATAACTAAAGTTAGCTGCCCTGGACTATTCACCCCCTAGTCTCAATTTAAGAAGATCCCCATGGCCACAGGGCCCCTGCCTGGGGGCTTGTCACCTCCCCCACCTTCTTCCTGAGTCATTCCTGCAGCCTTGCTCCCTAACCTGCCCCACAGCCTTGCCTGGATTTCTATCTCCCTGGCTTGGTGCCAGTTCCTCCAAGTCGATGGCACCTCCCTCCCTCTCAACCACTTGAGCAAACTCCAAGACATCTTCTACCCCAACACCAGCAATTGTGCCAAGGGCCATTAGGCTCTCAGCATGACTATTTTTAGAGACCCCGTGTCTGTCACTGAAACCTTTTTTGTGGGAGACTATTCCTCCCATCTGCAACAGCTGCCCCTGCTGACTGCCCTTCTCTCCTCCCTCTCATCCCAGAGAAACAGGTCAGCTGGGAGCTTCTGCCCCCACTGCCTAGGGACCAACAGGGGCAGGAGGCAGTCACTGACCCCGAGACGTTTGCATCCTGCACAGCTAGAGATCCTTTATTAAAAGCACACTGTTGGTTTCTG", "exons" : [ { "id" : "ENSE00002269724", "chromosome" : "1", "start" : 11874, "end" : 12227, "strand" : "+", "phase" : -1, "exonNumber" : 1, "sequence" : "CTTGCCGTCAGCCTTTTCTTTGACCTCTTCTTTCTGTTCATGTGTATTTGCTGTCTCTTAGCCCAGACTTCCCGTGTCCTTTCCACCGGGCCTTTGAGAGGTCACAGGGTCTTGATGCTGTGGTCTTCATCTGCAGGTGTCTGACTTCCAGCAACTGCTGGCCTGTGCCAGGGTGCAAGCTGAGCACTGGAGTGGAGTTTTCCTGTGGAGAGGAGCCATGCCTAGAGTGGGATGGGCCATTGTTCATCTTCTGGCCCCTGTTGTCTGCATGTAACTTAATACCACAACCAGGCATAGGGGAAAGATTGGAGGAAAGATGAGTGAGAGCATCAACTTCTCTCACAACCTAGGCCA" }, { "id" : "ENSE00002270865", "chromosome" : "1", "start" : 12595, "end" : 12721, "strand" : "+", "phase" : -1, "exonNumber" : 2, "sequence" : "GCTCCTGTCTCCCCCCAGGTGTGTGGTGATGCCAGGCATGCCCTTCCCCAGCATCAGGTCTCCAGAGCTGCAGAAGACGACGGCCGACTTGGATCACACTCTTGTGAGTGTCCCCAGTGTTGCAGAG" }, { "id" : "ENSE00002216795", "chromosome" : "1", "start" : 13403, "end" : 13655, "strand" : "+", "phase" : -1, "exonNumber" : 3, "sequence" : "AGCCTCCACCACCCCGAGATCACATTTCTCACTGCCTTTTGTCTGCCCAGTTTCACCAGAAGTAGGCCTCTTCCTGACAGGCAGCTGCACCACTGCCTGGCGCTGTGCCCTTCCTTTGCTCTGCCCGCTGGAGACGGTGTTTGTCATGGGCCTGGTCTGCAGGGATCCTGCTACAAAGGTGAAACCCAGGAGAGTGTGGAGTCCAGAGTGTTGCCAGGACCCAGGCACAGGCATTAGTGCCCGTTGGAGAAAA" }, { "id" : "ENSE00002303382", "chromosome" : "1", "start" : 13661, "end" : 14409, "strand" : "+", "phase" : -1, "exonNumber" : 4, "sequence" : "GAATCCCGAAGAAATGGTGGGTCCTGGCCATCCGTGAGATCTTCCCAGGGCAGCTCCCCTCTGTGGAATCCAATCTGTCTTCCATCCTGCGTGGCCGAGGGCCAGGCTTCTCACTGGGCCTCTGCAGGAGGCTGCCATTTGTCCTGCCCACCTTCTTAGAAGCGAGACGGAGCAGACCCATCTGCTACTGCCCTTTCTATAATAACTAAAGTTAGCTGCCCTGGACTATTCACCCCCTAGTCTCAATTTAAGAAGATCCCCATGGCCACAGGGCCCCTGCCTGGGGGCTTGTCACCTCCCCCACCTTCTTCCTGAGTCATTCCTGCAGCCTTGCTCCCTAACCTGCCCCACAGCCTTGCCTGGATTTCTATCTCCCTGGCTTGGTGCCAGTTCCTCCAAGTCGATGGCACCTCCCTCCCTCTCAACCACTTGAGCAAACTCCAAGACATCTTCTACCCCAACACCAGCAATTGTGCCAAGGGCCATTAGGCTCTCAGCATGACTATTTTTAGAGACCCCGTGTCTGTCACTGAAACCTTTTTTGTGGGAGACTATTCCTCCCATCTGCAACAGCTGCCCCTGCTGACTGCCCTTCTCTCCTCCCTCTCATCCCAGAGAAACAGGTCAGCTGGGAGCTTCTGCCCCCACTGCCTAGGGACCAACAGGGGCAGGAGGCAGTCACTGACCCCGAGACGTTTGCATCCTGCACAGCTAGAGATCCTTTATTAAAAGCACACTGTTGGTTTCTG" } ] }, { "id" : "ENST00000450305", "name" : "DDX11L1-001", "biotype" : "transcribed_unprocessed_pseudogene", "status" : "KNOWN", "chromosome" : "1", "start" : 12010, "end" : 13670, "strand" : "+", "cDnaSequence" : "GTGTCTGACTTCCAGCAACTGCTGGCCTGTGCCAGGGTGCAAGCTGAGTTGGAGGAAAGATGAGTGAGAGCATCAACTTCTCTCACAACCTAGGCCAGTGTGTGGTGATGCCAGGCATGCCCTTCCCCAGCATCAGGTCTCCAGAGCTGCAGAAGACGACGGCCGACTTGGATCACACTCTTCTCAGAGCCCAGGCCAGGGGCCCCCAAGAAAGGCTCTGGTGGAGAACCTGTGCATGAAGGCTGTCAACCAGTCCATAGGCAGGGCCATCAGGCACCAAAGGGATTCTGCCAGCATAGTGCTCCTGGACCAGTGATACACCCGGCACCCTGTCCTGGACACGCTGTTGGCCTGGATCTGAGCCCTGGTGGAGGTCAAAGCCACCTTTGGTTCTGCCATTGCTGCTGTGTGGAATTTCACCAGAAGTAGGCCTCTTCCTGACAGGCAGCTGCACCACTGCCTGGCGCTGTGCCCTTCCTTTGCTCTGCCCGCTGGAGACGGTGTTTGTCATGGGCCTGGTCTGCAGGGATCCTGCTACAAAGGTGAAACCCAGGAGAGTGTGGAGTCCAGAGTGTTGCCAGGACCCAGGCACAGGCATTAGTGCCCGTTGGAGAAAACAGGGGAATCCCGAA", "xrefs" : [ { "id" : "ENSG00000223972", "dbName" : "ensembl_gene", "dbDisplayName" : "Ensembl gene" }, { "id" : "OTTHUMG00000000961", "dbName" : "vega_gene", "dbDisplayName" : "Vega gene" }, { "id" : "DDX11L1", "dbName" : "vega_gene", "dbDisplayName" : "Vega gene" }, { "id" : "OTTHUMG00000000961", "dbName" : "havana_gene", "dbDisplayName" : "Havana gene" }, { "id" : "ENSG00000223972", "dbName" : "expression_atlas", "dbDisplayName" : "Expression Atlas" }, { "id" : "DDX11L2", "dbName" : "entrezgene", "dbDisplayName" : "EntrezGene" }, { "id" : "DDX11L16", "dbName" : "entrezgene", "dbDisplayName" : "EntrezGene" }, { "id" : "DDX11L1", "dbName" : "entrezgene", "dbDisplayName" : "EntrezGene" }, { "id" : "DDX11L5", "dbName" : "entrezgene", "dbDisplayName" : "EntrezGene" }, { "id" : "DDX11L1", "dbName" : "hgnc_symbol", "dbDisplayName" : "HGNC Symbol" }, { "id" : "Hs.714157", "dbName" : "unigene", "dbDisplayName" : "UniGene" }, { "id" : "Hs.740212", "dbName" : "unigene", "dbDisplayName" : "UniGene" }, { "id" : "DDX11L2", "dbName" : "wikigene", "dbDisplayName" : "WikiGene" }, { "id" : "DDX11L16", "dbName" : "wikigene", "dbDisplayName" : "WikiGene" }, { "id" : "DDX11L1", "dbName" : "wikigene", "dbDisplayName" : "WikiGene" }, { "id" : "DDX11L5", "dbName" : "wikigene", "dbDisplayName" : "WikiGene" }, { "id" : "ENST00000450305", "dbName" : "ensembl_transcript", "dbDisplayName" : "Ensembl transcript" }, { "id" : "DDX11L1-001", "dbName" : "vega_transcript", "dbDisplayName" : "Vega transcript" }, { "id" : "OTTHUMT00000002844", "dbName" : "vega_transcript", "dbDisplayName" : "Vega transcript" }, { "id" : "uc001aaa.3", "dbName" : "ucsc_stable_id", "dbDisplayName" : "UCSC Stable ID" }, { "id" : "uc001aaa", "dbName" : "ucsc_stable_id", "dbDisplayName" : "UCSC Stable ID" }, { "id" : "DDX11L1-001", "dbName" : "hgnc_transcript_name", "dbDisplayName" : "HGNC transcript name" }, { "id" : "OTTHUMT00000002844", "dbName" : "havana_transcript", "dbDisplayName" : "Havana transcript" }, { "id" : "223777_at", "dbName" : "hg_u133b", "dbDisplayName" : "HG-U133B" }, { "id" : "223777_at", "dbName" : "hg_u133_plus_2", "dbDisplayName" : "HG-U133_Plus_2" }, { "id" : "g13477210_3p_at", "dbName" : "u133_x3p", "dbDisplayName" : "U133_X3P" }, { "id" : "48336_at", "dbName" : "hg_u95b", "dbDisplayName" : "HG-U95B" } ], "exons" : [ { "id" : "ENSE00001948541", "chromosome" : "1", "start" : 12010, "end" : 12057, "strand" : "+", "phase" : -1, "exonNumber" : 1, "sequence" : "GTGTCTGACTTCCAGCAACTGCTGGCCTGTGCCAGGGTGCAAGCTGAG" }, { "id" : "ENSE00001671638", "chromosome" : "1", "start" : 12179, "end" : 12227, "strand" : "+", "phase" : -1, "exonNumber" : 2, "sequence" : "TTGGAGGAAAGATGAGTGAGAGCATCAACTTCTCTCACAACCTAGGCCA" }, { "id" : "ENSE00001758273", "chromosome" : "1", "start" : 12613, "end" : 12697, "strand" : "+", "phase" : -1, "exonNumber" : 3, "sequence" : "GTGTGTGGTGATGCCAGGCATGCCCTTCCCCAGCATCAGGTCTCCAGAGCTGCAGAAGACGACGGCCGACTTGGATCACACTCTT" }, { "id" : "ENSE00001799933", "chromosome" : "1", "start" : 12975, "end" : 13052, "strand" : "+", "phase" : -1, "exonNumber" : 4, "sequence" : "CTCAGAGCCCAGGCCAGGGGCCCCCAAGAAAGGCTCTGGTGGAGAACCTGTGCATGAAGGCTGTCAACCAGTCCATAG" }, { "id" : "ENSE00001746346", "chromosome" : "1", "start" : 13221, "end" : 13374, "strand" : "+", "phase" : -1, "exonNumber" : 5, "sequence" : "GCAGGGCCATCAGGCACCAAAGGGATTCTGCCAGCATAGTGCTCCTGGACCAGTGATACACCCGGCACCCTGTCCTGGACACGCTGTTGGCCTGGATCTGAGCCCTGGTGGAGGTCAAAGCCACCTTTGGTTCTGCCATTGCTGCTGTGTGGAA" }, { "id" : "ENSE00001863096", "chromosome" : "1", "start" : 13453, "end" : 13670, "strand" : "+", "phase" : -1, "exonNumber" : 6, "sequence" : "TTTCACCAGAAGTAGGCCTCTTCCTGACAGGCAGCTGCACCACTGCCTGGCGCTGTGCCCTTCCTTTGCTCTGCCCGCTGGAGACGGTGTTTGTCATGGGCCTGGTCTGCAGGGATCCTGCTACAAAGGTGAAACCCAGGAGAGTGTGGAGTCCAGAGTGTTGCCAGGACCCAGGCACAGGCATTAGTGCCCGTTGGAGAAAACAGGGGAATCCCGAA" } ] } ], "annotation" : { "expression" : [ { "geneName" : "ENSG00000223972", "experimentalFactor" : "organism_part", "factorValue" : "subthalamic nucleus", "experimentId" : "E-GEOD-7307", "technologyPlatform" : "A-AFFY-44", "expression" : "UP", "pvalue" : 0.042995553 }, { "geneName" : "ENSG00000223972", "experimentalFactor" : "organism_part", "factorValue" : "midbrain", "experimentId" : "E-GEOD-7307", "technologyPlatform" : "A-AFFY-44", "expression" : "UP", "pvalue" : 0.0062790364 }, { "geneName" : "ENSG00000223972", "experimentalFactor" : "organism_part", "factorValue" : "duodenum", "experimentId" : "E-GEOD-7307", "technologyPlatform" : "A-AFFY-44", "expression" : "DOWN", "pvalue" : 0.042604048 }, { "geneName" : "ENSG00000223972", "experimentalFactor" : "organism_part", "factorValue" : "endometrium", "experimentId" : "E-GEOD-7307", "technologyPlatform" : "A-AFFY-44", "expression" : "DOWN", "pvalue" : 5.1775533e-8 }, { "geneName" : "ENSG00000223972", "experimentalFactor" : "organism_part", "factorValue" : "testis", "experimentId" : "E-GEOD-7307", "technologyPlatform" : "A-AFFY-44", "expression" : "UP", "pvalue" : 2.143112e-17 }, { "geneName" : "ENSG00000223972", "experimentalFactor" : "organism_part", "factorValue" : "medulla", "experimentId" : "E-GEOD-7307", "technologyPlatform" : "A-AFFY-44", "expression" : "UP", "pvalue" : 0.019977553 }, { "geneName" : "ENSG00000223972", "experimentalFactor" : "organism_part", "factorValue" : "myometrium", "experimentId" : "E-GEOD-7307", "technologyPlatform" : "A-AFFY-44", "expression" : "DOWN", "pvalue" : 2.5654785e-9 }, { "geneName" : "ENSG00000223972", "experimentalFactor" : "organism_part", "factorValue" : "bone marrow", "experimentId" : "E-GEOD-7307", "technologyPlatform" : "A-AFFY-44", "expression" : "UP", "pvalue" : 0.002970778 }, { "geneName" : "ENSG00000223972", "experimentalFactor" : "organism_part", "factorValue" : "penis", "experimentId" : "E-GEOD-7307", "technologyPlatform" : "A-AFFY-44", "expression" : "DOWN", "pvalue" : 0.045263104 }, { "geneName" : "ENSG00000223972", "experimentalFactor" : "organism_part", "factorValue" : "hippocampus", "experimentId" : "E-GEOD-7307", "technologyPlatform" : "A-AFFY-44", "expression" : "UP", "pvalue" : 0.047213476 }, { "geneName" : "ENSG00000223972", "experimentalFactor" : "organism_part", "factorValue" : "ventral tegmental area", "experimentId" : "E-GEOD-7307", "technologyPlatform" : "A-AFFY-44", "expression" : "UP", "pvalue" : 0.002364098 }, { "geneName" : "ENSG00000223972", "experimentalFactor" : "organism_part", "factorValue" : "prostate", "experimentId" : "E-GEOD-7307", "technologyPlatform" : "A-AFFY-44", "expression" : "DOWN", "pvalue" : 2.387307e-8 }, { "geneName" : "ENSG00000223972", "experimentalFactor" : "organism_part", "factorValue" : "ovary", "experimentId" : "E-GEOD-7307", "technologyPlatform" : "A-AFFY-44", "expression" : "DOWN", "pvalue" : 0.03273902 }, { "geneName" : "ENSG00000223972", "experimentalFactor" : "organism_part", "factorValue" : "vagina", "experimentId" : "E-GEOD-7307", "technologyPlatform" : "A-AFFY-44", "expression" : "DOWN", "pvalue" : 0.033432543 }, { "geneName" : "ENSG00000223972", "experimentalFactor" : "organism_part", "factorValue" : "urethra", "experimentId" : "E-GEOD-7307", "technologyPlatform" : "A-AFFY-44", "expression" : "DOWN", "pvalue" : 0.0006856108 }, { "geneName" : "ENSG00000223972", "experimentalFactor" : "organism_part", "factorValue" : "cervix", "experimentId" : "E-GEOD-7307", "technologyPlatform" : "A-AFFY-44", "expression" : "DOWN", "pvalue" : 0.043240547 }, { "geneName" : "ENSG00000223972", "experimentalFactor" : "organism_part", "factorValue" : "prostate", "experimentId" : "E-GEOD-24283", "technologyPlatform" : "A-ENST-3", "expression" : "DOWN", "pvalue" : 0.0012167058 }, { "geneName" : "ENSG00000223972", "experimentalFactor" : "organism_part", "factorValue" : "lung", "experimentId" : "E-GEOD-17032", "technologyPlatform" : "A-AFFY-44", "expression" : "UP", "pvalue" : 0.027921943 }, { "geneName" : "ENSG00000223972", "experimentalFactor" : "organism_part", "factorValue" : "skin", "experimentId" : "E-GEOD-17032", "technologyPlatform" : "A-AFFY-44", "expression" : "DOWN", "pvalue" : 0.027921943 }, { "geneName" : "ENSG00000223972", "experimentalFactor" : "organism_part", "factorValue" : "cerebrospinal fluid", "experimentId" : "E-MTAB-69", "technologyPlatform" : "A-AFFY-44", "expression" : "DOWN", "pvalue" : 1.493068e-31 }, { "geneName" : "ENSG00000223972", "experimentalFactor" : "organism_part", "factorValue" : "testis", "experimentId" : "E-GEOD-15431", "technologyPlatform" : "A-AFFY-44", "expression" : "DOWN", "pvalue" : 0.04228144 }, { "geneName" : "ENSG00000223972", "experimentalFactor" : "organism_part", "factorValue" : "ovary", "experimentId" : "E-GEOD-15431", "technologyPlatform" : "A-AFFY-44", "expression" : "UP", "pvalue" : 0.04228144 }, { "geneName" : "ENSG00000223972", "experimentalFactor" : "organism_part", "factorValue" : "bone", "experimentId" : "E-GEOD-13548", "technologyPlatform" : "A-AFFY-44", "expression" : "DOWN", "pvalue" : 0.00026690465 }, { "geneName" : "ENSG00000223972", "experimentalFactor" : "organism_part", "factorValue" : "cervix", "experimentId" : "E-GEOD-13548", "technologyPlatform" : "A-AFFY-44", "expression" : "DOWN", "pvalue" : 0.014277325 }, { "geneName" : "ENSG00000223972", "experimentalFactor" : "organism_part", "factorValue" : "colon", "experimentId" : "E-GEOD-13548", "technologyPlatform" : "A-AFFY-44", "expression" : "UP", "pvalue" : 0.0000011339075 } ] }, "_chunkIds" : [ "1_2_5k" ] }
```

# Genome Info

General chromosome info:





