Following steps [install Prizms](https://github.com/timrdf/prizms/wiki/Installing-Prizms) on our server.

### The prereqs

* Base domain: http://locv.tw.rpi.edu
* Git repo: git@github.com:timrdf/locv.git
* datahub.io entry: http://datahub.io/dataset/locv

### Installation

Get curl:

```
sudo apt-get update; sudo apt-get install curl
```

Get Prizms:

```
cd; bash < <(curl -sL http://purl.org/twc/install/prizms | grep -v "^#..bin/bash$")
```

Install Prizms using 8 configuration parameters:

```
opt/prizms/bin/install.sh --me http://tw.rpi.edu/instances/TimLebo --proj-user locv --repos git@github.com:timrdf/locv.git --upstream-ckan --our-base-uri http://locv.tw.rpi.edu --our-source-id us --our-datahub-id locv
```

### Getting started with the data: Access metadata

First, we get a copy of the repository:

```
git clone git@github.com:timrdf/locv.git
```

We can then record access metadata for the BMS-26 dataset listed at http://lmb.informatik.uni-freiburg.de/resources/datasets/moseg.en.html using the following [csv2rdf4lod](https://github.com/timrdf/csv2rdf4lod-automation/wiki) commands. The access metadata ends up in our GitHub repository at [access.ttl](https://github.com/timrdf/locv/blob/master/data/source/lmb-informatik-uni-freiburg-de/bms-26/access.ttl) and [page.ttl](https://github.com/timrdf/locv/blob/master/data/source/lmb-informatik-uni-freiburg-de/bms-26/page.ttl).

```
bash-3.2$ cd locv/data/source
bash-3.2$ cr-dcat-retrieval-url.sh bms-26 http://lmb.informatik.uni-freiburg.de/resources/datasets/moseg_dataset.zip
Q: Make directory for source-id/dataset-id: "lmb-informatik-uni-freiburg-de/bms-26" ? [y/n] y
source/lmb-informatik-uni-freiburg-de/bms-26/access.ttl

bash-3.2$ cd lmb-informatik-uni-freiburg-de/bms-26/
bash-3.2$ cr-page.sh http://lmb.informatik.uni-freiburg.de/resources/datasets/moseg.en.html
source/lmb-informatik-uni-freiburg-de/bms-26/page.ttl

bash-3.2$ git add -f page.ttl access.ttl 
bash-3.2$ git commit -m 'bms-26 metadata'
bash-3.2$ git push
```

### Retrieving datasets on the server

Based on the new metadata in the repository (i.e, the [access.ttl](https://github.com/timrdf/locv/blob/master/data/source/vision-mas-ecp-fr/facades-benchmark-2011/access.ttl) file), the Prizms server will:

* recognize the access metadata, 
* set up a new versioned dataset, 
* download the zip (capturing its provenance)
* analyze the file formats of the zip and its contents,
* extract the zip (capturing its provenance) 

For example, for the dataset `source/vision-mas-ecp-fr/facades-benchmark-2011`, Prizms set up a new version `version/2011-May-31` with a `source/` directory containing the files:

```
cr-droid.ttl                    
ground_truth_2011.zip           monge_42.png
ground_truth_2011.zip.prov.ttl  monge_42.png.prov.ttl
```

`source/ground_truth_2011.zip.prov.ttl` contains the provenance of downloading the zip from http://vision.mas.ecp.fr:

```
<ground_truth_2011.zip>
   a nfo:FileDataObject, prov:Entity, pmlp:Information;
   prov:wasQuotedFrom      <http://vision.mas.ecp.fr/Personnel/teboul/files/ground_truth_2011.zip>;
   prov:qualifiedQuotation <quotation_7077d5c3-6c21-45c5-8533-d32d8678b7b3>;
.
<quotation_7077d5c3-6c21-45c5-8533-d32d8678b7b3>
   a prov:Quotation;
   prov:entity <http://vision.mas.ecp.fr/Personnel/teboul/files/ground_truth_2011.zip>;
   prov:atTime "2014-02-06T17:09:07+00:00"^^xsd:dateTime;
.
```

`cr-droid.ttl` includes file format and zip containment metadata:

```
@prefix dcterms: <http://purl.org/dc/terms/> .
<ground_truth_2011.zip>
   dcterms:format <http://provenanceweb.org/formats/pronom/x-fmt/263> .
   dcterms:hasPart <ground_truth_2011.zip/monge_42.png>;
.

<ground_truth_2011.zip/monge_42.png>
   dcterms:isPartOf <ground_truth_2011.zip>;
   dcterms:format   <http://provenanceweb.org/formats/pronom/fmt/11>;
.

<monge_42.png> dcterms:format <http://provenanceweb.org/formats/pronom/fmt/11> .
```

`source/monge_42.png.prov.ttl` contains the provenance of extracting `monge_42.png` from `ground_truth_2011.zip`:

```
<monge_42.png>
   a pmlp:Information, prov:Entity;
   prov:wasQuotedFrom <ground_truth_2011.zip>;
```

### Publishing the dataset and its metadata, provenance

All of the provenance and metadata (in RDF) gets published as the dataset with URI http://locv.tw.rpi.edu/source/vision-mas-ecp-fr/dataset/facades-benchmark-2011/version/2011-May-31. That dataset will mention the zip file that we downloaded (e.g. [ground_truth_2011.zip](http://locv.tw.rpi.edu/source/vision-mas-ecp-fr/file/facades-benchmark-2011/version/2011-May-31/source/ground_truth_2011.zip)), and the image files that we extracted from it (e.g. [monge_42.png](http://locv.tw.rpi.edu/source/vision-mas-ecp-fr/file/facades-benchmark-2011/version/2011-May-31/source/monge_42.png)). So, the data can be accessed by walking/querying its RDF metadata descriptions.

[results](http://locv.tw.rpi.edu/sparql?default-graph-uri=&query=PREFIX+foaf%3A+%3Chttp%3A%2F%2Fxmlns.com%2Ffoaf%2F0.1%2F%3E%0D%0APREFIX+dcterms%3A+%3Chttp%3A%2F%2Fpurl.org%2Fdc%2Fterms%2F%3E%0D%0ASELECT+*%0D%0AWHERE+%7B%0D%0A++GRAPH+%3Chttp%3A%2F%2Flocv.tw.rpi.edu%2Fsource%2Fvision-mas-ecp-fr%2Fdataset%2Ffacades-benchmark-2011%2Fversion%2F2011-May-31%3E+%7B+%0D%0A++++%3Fs+dcterms%3Aformat+%3Fo%0D%0A++%7D%0D%0A%7D++&format=text%2Fhtml&timeout=0&debug=on) of:

```
PREFIX foaf: <http://xmlns.com/foaf/0.1/>
PREFIX dcterms: <http://purl.org/dc/terms/>
SELECT *
WHERE {
  GRAPH <http://locv.tw.rpi.edu/source/vision-mas-ecp-fr/dataset/facades-benchmark-2011/version/2011-May-31> { 
    ?s dcterms:format ?o
  }
}  
```
### What is next?

* [[Datasets]]