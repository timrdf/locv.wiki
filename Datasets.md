### What is first

* We are [[using Prizms]] to coordinate our organization of Computer Vision datasets.

### What we will cover

This page describes how to organize the variety of Computer Vision datasets using the [Prizms](https://github.com/timrdf/prizms/wiki) Linked Data platform.

### Let's get to it

We can record access metadata for the BMS-26 dataset listed at http://lmb.informatik.uni-freiburg.de/resources/datasets/moseg.en.html using the following [csv2rdf4lod](https://github.com/timrdf/csv2rdf4lod-automation/wiki) commands. The access metadata ends up in our GitHub repository at [access.ttl](https://github.com/timrdf/locv/blob/master/data/source/lmb-informatik-uni-freiburg-de/bms-26/access.ttl) and [page.ttl](https://github.com/timrdf/locv/blob/master/data/source/lmb-informatik-uni-freiburg-de/bms-26/page.ttl).

```
bash-3.2$ cd data/source/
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