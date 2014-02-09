### RDF Representation

In addition to the spreadsheet [cv-lineage.ods](https://github.com/timrdf/locv/blob/master/data/source/us/cv-lineage/version/latest/source/cv-lineage.ods), we also represent the CV Lineage dataset using the [Resource Description Framework](http://www.w3.org/TR/rdf11-primer/) (RDF). Doing so allows the CV Lineage dataset to interconnect with other datasets more easily -- including those that the CV Lineage dataset talks about. We provide an overview for how the RDF representation is derived from the OpenOffice spreadsheet. 

First, [unoconv](http://dag.wiee.rs/home-made/unoconv/) is a converter between OpenOffice.org document formats. We use it to convert the ODS file into CSV (We tried *jodconverter* and *odt2txt*, but neither was useful for our situation). The call to *unoconv* is placed within the [preparation trigger](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Triggers#wiki-2-preparation-triggers) ([see it here](https://github.com/timrdf/locv/blob/master/data/source/us/cv-lineage/version/prepare.sh#L27)).

```
$ sudo apt-get install unoconv
$ cd data/source/us/cv-lineage/version/latest
$ unoconv --doctype=spreadsheet --format=csv --stdout source/cv-lineage.ods 
"originator","dataset","deriver","dataset","description"
"vision-mas-ecp-fr","facades-benchmark-2011","esat-kuleuven-be","three-layered-facade","annotations are imprecise, new annotations"
```

Next, we use [csv2rdf4lod](https://github.com/timrdf/csv2rdf4lod-automation/wiki) to transform the CSV into RDF according to [these transformation parameters](https://github.com/timrdf/locv/blob/master/data/source/us/cv-lineage/version/e1.params.ttl).

```
$ cd data/source/us/cv-lineage/version/latest
$ ../prepare.sh 

---------------------------------- justify ---------------------------------------
source/cv-lineage.ods (a conv:Unoconv_Engine applying conv:unoconv_Method) -> manual/cv-lineage.csv
manual/cv-lineage.csv came from source/cv-lineage.ods
source/cv-lineage.ods -> manual/cv-lineage.csv
--------------------------------------------------------------------------------
$ ./convert-cv-lineage.sh
```

The dataset's URI is http://locv.tw.rpi.edu/source/us/dataset/cv-lineage/version/latest. http://locv.tw.rpi.edu/graph/http/locv.tw.rpi.edu/source/us/dataset/cv-lineage/version/latest shows a summary of the dataset loaded in the SPARQL endpoint.