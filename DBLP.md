[source/dblp.uni-trier.de/dblp/version/latest](https://github.com/timrdf/locv/tree/master/data/source/dblp.uni-trier.de/dblp/version/latest)

Pointers from DBLP:
* [XML document structure](http://dblp.dagstuhl.de/faq/What+do+I+find+in+dblp+xml.html)
* [Parser](http://dblp.dagstuhl.de/faq/How+to+parse+dblp+xml.html) and [simpleparser/](http://dblp.uni-trier.de/db/about/simpleparser/)

The XML document has three types of elements:
* `<article>`s from 2:
* `<inproceedings` from s:s
* `<www` from x:y

```
<article mdate="2011-01-11" key="journals/acta/Saxena96">
   <author>Sanjeev Saxena</author>
   <title>Parallel Integer Sorting and Simulation Amongst CRCW Models.</title>
   <pages>607-619</pages>
   <year>1996</year>
   <volume>33</volume>
   <journal>Acta Inf.</journal>
   <number>7</number>
   <url>db/journals/acta/acta33.html#Saxena96</url>
   <ee>http://dx.doi.org/10.1007/BF03036466</ee>
</article>
```

http://dblp.uni-trier.de/rec/rdf/journals/acta/Saxena96.rdf gives

```
@prefix rdf:     <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix dblp:    <http://dblp.uni-trier.de/rdf/schema-2015-01-26#> .
@prefix owl:     <http://www.w3.org/2002/07/owl#> .
@prefix dcterms: <http://purl.org/dc/terms/> .
@prefix foaf:    <http://xmlns.com/foaf/0.1> .
@prefix bibtex:  <http://data.bibbase.org/ontology/#> .

<http://dblp.uni-trier.de/rec/journals/acta/Saxena96>
    a dblp:Publication;
    dblp:publicationType dblp:Article;
    dblp:bibtexType    bibtex:Article;
    dblp:title      "Parallel Integer Sorting and Simulation Amongst CRCW Models.";
    dblp:authoredBy <http://dblp.uni-trier.de/pers/s/Saxena:Sanjeev>;
    dblp:publicationLastModifiedDate   "Tue, 11 Jan 2011 17:20:23 +0100";
    dblp:publishedInJournal            "Acta Inf.";
    dblp:yearOfPublication             "1996";
    dblp:publishedInJournalVolume      "33";
    dblp:publishedInJournalVolumeIssue "7";
    dblp:pageNumbers                   "607-619";
    dcterms:license <http://www.opendatacommons.org/licenses/by/> ;
    dblp:primaryElectronicEdition <http://dx.doi.org/10.1007/BF03036466> ;
    owl:sameAs                    <http://dblp.org/rec/journals/acta/Saxena96> .
```

[grddl.xsl](https://github.com/timrdf/locv/blob/master/data/source/dblp.uni-trier.de/dblp/src/grddl.xsl) run by [conversion trigger](https://github.com/timrdf/locv/blob/master/data/source/dblp.uni-trier.de/dblp/version/latest/convert.sh#L16) produces 220,238,696 triples.

* 1,304,121 articles
* 27,191 proceedingss
* 1,635,528 inproceedingss
* 34,430 incollections
* 11,728 books
* 6,959 phdthesiss
* 9 mastersthesiss
* 1,583,002 wwws

1,276,140 "electronic editions" `<db/journals/dr/Bertino00.html>`, ftp://ftp.research.microsoft.com/pub/debull/A05june/gray.ps, http://arxiv.org/abs/0708.1512, http://content.iospress.com/articles/in-silico-biology/isb00337, http://dl.acm.org/citation.cfm?id=543519, http://doi.acm.org/10.1145/1015530.1015577, http://afp.sourceforge.net/entries/Roy_Floyd_Warshall.shtml, http://doi.ieeecomputersociety.org/10.1109/2.485858, http://dx.doi.org/10.1002/asi.20883, http://eprint.iacr.org/2004/152, http://search.ieice.org/bin/summary.php?id=e93-b_1_125