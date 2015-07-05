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