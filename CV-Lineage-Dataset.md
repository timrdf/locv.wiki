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

[results](http://locv.tw.rpi.edu/sparql?default-graph-uri=&query=PREFIX+foaf%3A+%3Chttp%3A%2F%2Fxmlns.com%2Ffoaf%2F0.1%2F%3E%0D%0APREFIX+dcterms%3A+%3Chttp%3A%2F%2Fpurl.org%2Fdc%2Fterms%2F%3E%0D%0APREFIX+prov%3A+%3Chttp%3A%2F%2Fwww.w3.org%2Fns%2Fprov%23%3E%0D%0A%0D%0ASELECT+%3Fderivation+%3Foriginator+%3Fwhy+%3Frecord%0D%0AWHERE+%7B%0D%0A++GRAPH+%3Fg+%7B+%0D%0A++++%3Fderivation+%0D%0A+++++++prov%3AqualifiedDerivation+%3Frecord+.%0D%0A++++%3Frecord%0D%0A+++++++a+prov%3ADerivation%3B+%0D%0A+++++++prov%3Aentity+%3Foriginator%0D%0A++++.%0D%0A++++optional+%7B+%3Frecord+dcterms%3Adescription+%3Fwhy+%7D%0D%0A++%7D%0D%0A%7D++&format=text%2Fhtml&timeout=0&debug=on) returns [the first entry](http://locv.tw.rpi.edu/source/us/dataset/cv-lineage/vision-mas-ecp-fr/facades-benchmark-2011/esat-kuleuven-be/three-layered-facade)

```
PREFIX dcterms: <http://purl.org/dc/terms/>
PREFIX prov:    <http://www.w3.org/ns/prov#>

SELECT ?derivation ?originator ?why ?record
WHERE {
  GRAPH ?g { 
    ?derivation 
       prov:qualifiedDerivation ?record .
    ?record
       a prov:Derivation; 
       prov:entity ?originator
    .
    optional { ?record dcterms:description ?why }
  }
}  
```
