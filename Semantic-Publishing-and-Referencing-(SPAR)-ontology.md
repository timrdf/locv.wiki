* http://sempublishing.sourceforge.net/ provides a great overview.
* http://tw.rpi.edu/web/inside/ideas/SPAREvaluation has some of our ancient notes.

## C4O

http://www.essepuntato.it/lode/http://purl.org/spar/c4o

We'll use an example from [[cv foundation]]'s [CVPR 2015 open access listing](http://www.cv-foundation.org/openaccess/CVPR2015.py), which provides bibtex (hidden in HTML behind Javascript...)

The following narrative in [Unconstrained 3D Face Reconstruction](http://www.cv-foundation.org/openaccess/content_cvpr_2015/papers/Roth_Unconstrained_3D_Face_2015_CVPR_paper.pdf) cites reference `[6]`:

```
The majority of reconstruction algorithms
take a point cloud as their input, including methods with
surface-smoothness priors (e.g., tangent planes [17], moving least squares [1], 
radial basis function [10], Poisson
surface reconstruction [22]), visibility-based methods [11],
data-driven methods [29], etc. More details on the topic are
in the state of the art report [6]. One of the most widely
used methods is the Poisson surface reconstruction [22] due                                                                                                                                   
largely to its efﬁciency and reliability.
```

In the references section, `[6]` is elaborated:

```
[6] M. Berger, A. Tagliasacchi, L. Seversky, P. Alliez, J. Levine,
A. Sharf, and C. Silva. State of the Art in Surface Reconstruction from Point Clouds.
EUROGRAPHICS star reports, 1(1):161–185, Apr. 2014. 2
```

The centerpiece of the model is the string “[6]”, which URI ending in `<in-text-ref/6>`.
That c4o:denotes a bibliographic reference with URI `<reference/6>` that in turn is a forbear:realizationOf a DOI-frienldy URI.
The string “[6]” is also part of a full sentence, which in turn is preceded and followed by sentences.
(Latest version of the stub example below is at [c4o-example.ttl](https://github.com/timrdf/locv/blob/master/data/source/cv-foundation-org/openaccess/version/wget/manual/c4o-example.ttl).)

```
@prefix prov: <http://www.w3.org/ns/prov#> .
@prefix frbr: <http://purl.org/vocab/frbr/core#> .
@prefix prv:  <http://purl.org/net/provenance/ns#> .
@prefix nif:  <http://persistence.uni-leipzig.org/nlp2rdf/ontologies/nif-core#> .
@prefix biro: <http://purl.org/spar/biro/> .
@prefix c4o:  <http://purl.org/spar/c4o/> .

</in-text-ref/6>
   prov:value "[6]";
   a prv:Immutable,
     nif:String, 
     c4o:InTextReferencePointer;
   c4o:denotes </reference/6>;
.

</reference/6>
   a biro:BibliographicReference,
     frbr:Expression;
   dcterms:identifier """[6] M. Berger, A. Tagliasacchi, L. Seversky, P. Alliez, J. Levine, A. Sharf, and C. Silva.
State of the Art in Surface Reconstruction from Point Clouds.
EUROGRAPHICS star reports, 1(1):161–185, Apr. 2014.""";
   biro:references <http://dx.doi.org/10.2312/egst.20141040>;
.

<http://dx.doi.org/10.2312/egst.20141040>
   a frbr:Endeavor;
.
```

Some Linked Data about the cited publication already exists:

```
curl -H "Accept: text/turtle" -L http://dx.doi.org/10.2312/egst.20141040

<http://dx.doi.org/10.2312/egst.20141040>
      <http://purl.org/dc/terms/creator>
              "Silva, Claudio T." , "Seversky, Lee M." , "Berger, Matthew" , "Alliez, Pierre" , "Levine, Joshua A." , "Sharf, Andrei" , "Tagliasacchi, Andrea" ;
      <http://purl.org/dc/terms/date> "2014" ;
      <http://purl.org/dc/terms/identifier> "10.2312/egst.20141040" ;
      <http://purl.org/dc/terms/publisher> "The Eurographics Association" ;
      <http://purl.org/dc/terms/title>
              "State of the Art in Surface Reconstruction from Point Clouds" ;
      <http://www.w3.org/2002/07/owl#sameAs>
              "info:doi/10.2312/egst.20141040" , "doi:10.2312/egst.20141040" .
```