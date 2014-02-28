###  Motion Segmentation Datasets

"surrogate" datasets parallel their main alternative, but pretend to actually derive themselves from the upstream dataset. The non-surrogate specifies the retrieval URL of the actual site while the surrogate specifies the retrieval URL of the upstream file. The surrogate "fills the gap" by secretly downloading the actual zip and asserting provenance about it as if it just derived it.

#### [Hopkins 155 dataset](https://github.com/timrdf/locv/tree/master/data/source/vision-jhu-edu/hopkins-155)
* originator
* [homepage](http://www.vision.jhu.edu/data/hopkins155), [dataset](http://www.vision.jhu.edu/downloads_4_16_13_NoLogin/fetchdata.php?id=1), [paper](http://www.cis.jhu.edu/~rvidal/publications/cvpr07-benchmark.pdf)
* [locv URI](http://locv.tw.rpi.edu/source/vision-jhu-edu/dataset/hopkins-155/version/2014-Feb-28), [named graph view](http://locv.tw.rpi.edu/graph/http/locv.tw.rpi.edu/source/vision-jhu-edu/dataset/hopkins-155/version/2014-Feb-28), need to make [cached zip](http://locv.tw.rpi.edu/source/vision-jhu-edu/file/hopkins-155/version/2014-Feb-28/source/Hopkins155.zip) more obvious...
    * TODO: needs to offer [pingback](http://www.w3.org/TR/prov-aq/#provenance-pingback) and [has_provenance](http://www.w3.org/TR/prov-aq/#resource-accessed-by-http) HTTP Link headers.

#### [BMS-26 dataset](https://github.com/timrdf/locv/tree/master/data/source/lmb-informatik-uni-freiburg-de/bms-26) ([surrogate](https://github.com/timrdf/locv/tree/master/data/source/lmb-informatik-uni-freiburg-de/bms-26-surrogate))
* derives from [Hopkins 155](https://github.com/timrdf/locv/wiki/Dataset-Citation-Examples#wiki-hopkins-155-dataset)
* [homepage](http://lmb.informatik.uni-freiburg.de/resources/datasets/moseg.en.html), [dataset](http://lmb.informatik.uni-freiburg.de/resources/datasets/moseg_dataset.zip), [paper](http://lmb.informatik.uni-freiburg.de/people/brox/pub/brox_eccv10.pdf)
* [locv URI](http://locv.tw.rpi.edu/source/lmb-informatik-uni-freiburg-de/dataset/bms-26-surrogate/version/2014-Feb-28), [named graph view](http://locv.tw.rpi.edu/graph/http/locv.tw.rpi.edu/source/lmb-informatik-uni-freiburg-de/dataset/bms-26-surrogate/version/2014-Feb-28), need to make [hopkins 155 zip](http://locv.tw.rpi.edu/source/lmb-informatik-uni-freiburg-de/file/bms-26-surrogate/version/2014-Feb-28/source/Hopkins155.zip), [result zip](http://locv.tw.rpi.edu/source/lmb-informatik-uni-freiburg-de/file/bms-26-surrogate/version/2014-Feb-28/manual/moseg_dataset.zip), and [paper](http://locv.tw.rpi.edu/source/lmb-informatik-uni-freiburg-de/file/bms-26-surrogate/version/2014-Feb-28/manual/brox_eccv10.pdf) more obvious...
    * TODO: needs to pingback to [Hopkins155.zip](http://locv.tw.rpi.edu/source/vision-jhu-edu/file/hopkins-155/version/2014-Feb-28/source/Hopkins155.zip).
    * TODO: needs to offer [pingback](http://www.w3.org/TR/prov-aq/#provenance-pingback) and [has_provenance](http://www.w3.org/TR/prov-aq/#resource-accessed-by-http) HTTP Link headers.

#### [FBMS-59 dataset](https://github.com/timrdf/locv/tree/master/data/source/lmb-informatik-uni-freiburg-de/fbms-59) ([surrogate](https://github.com/timrdf/locv/tree/master/data/source/lmb-informatik-uni-freiburg-de/fbms-59-surrogate))
* derives from [BMS-26](https://github.com/timrdf/locv/wiki/Dataset-Citation-Examples#wiki-bms-26-dataset)
* [homepage](http://lmb.informatik.uni-freiburg.de/resources/datasets/moseg.en.html) ([training dataset](http://lmb.informatik.uni-freiburg.de/resources/datasets/FBMS_Trainingset.tar.gz), [test dataset](http://lmb.informatik.uni-freiburg.de/resources/datasets/FBMS_Testset.tar.gz), [evaluation software](http://lmb.informatik.uni-freiburg.de/resources/datasets/fbms/pami2013_MoSeg_eval.tar.gz)), [paper](http://lmb.informatik.uni-freiburg.de/people/ochs/pub/ochs_pami2013.pdf)
* [locv URI](http://locv.tw.rpi.edu/source/lmb-informatik-uni-freiburg-de/dataset/fbms-59-surrogate/version/2014-Feb-28), [named graph view](http://locv.tw.rpi.edu/graph/http/locv.tw.rpi.edu/source/lmb-informatik-uni-freiburg-de/dataset/fbms-59-surrogate/version/2014-Feb-28), need to make [bms zip](http://locv.tw.rpi.edu/source/lmb-informatik-uni-freiburg-de/file/fbms-59-surrogate/version/2014-Feb-28/source/moseg_dataset.zip), [training zip](http://locv.tw.rpi.edu/source/lmb-informatik-uni-freiburg-de/file/fbms-59-surrogate/version/2014-Feb-28/manual/FBMS_Trainingset.tar.gz), [testing zip](http://locv.tw.rpi.edu/source/lmb-informatik-uni-freiburg-de/file/fbms-59-surrogate/version/2014-Feb-28/manual/FBMS_Testset.tar.gz), [code zip](http://locv.tw.rpi.edu/source/lmb-informatik-uni-freiburg-de/file/fbms-59-surrogate/version/2014-Feb-28/manual/pami2013_MoSeg_eval.tar.gz), and [paper](http://locv.tw.rpi.edu/source/lmb-informatik-uni-freiburg-de/file/fbms-59-surrogate/version/2014-Feb-28/manual/ochs_pami2013.pdf) more obvious.
    * TODO: needs to pingback to [moseg_dataset.zip](http://locv.tw.rpi.edu/source/lmb-informatik-uni-freiburg-de/file/bms-26-surrogate/version/2014-Feb-28/manual/moseg_dataset.zip).
    * TODO: needs to offer [pingback](http://www.w3.org/TR/prov-aq/#provenance-pingback) and [has_provenance](http://www.w3.org/TR/prov-aq/#resource-accessed-by-http) HTTP Link headers.

### Papers using Datasets

#### STUDD

#### [Object Segmentation by Long Term Analysis of Point Trajectories](https://github.com/timrdf/locv/tree/master/data/source/eecs-berkeley-edu/paper-brox2010eccv) ([surrogate](https://github.com/timrdf/locv/tree/master/data/source/eecs-berkeley-edu/paper-brox2010eccv-surrogate))

* identifier `brox2010eccv`
* [paper](http://lmb.informatik.uni-freiburg.de/Publications/2010/Bro10c/brox_eccv10.pdf)
* Evaluates against [BMS-26](https://github.com/timrdf/locv/wiki/Dataset-Citation-Examples#wiki-bms-26-dataset-surrogate)
* New evaluation measures
   * `density`
   * `overall clustering error`
   * `average clustering error`
   * `over-segmentation error`
* Compares against
   * `vidal2003cvpr`
   * `yan2006eccv`
   * `rao2008cvpr`
* [locv URI](http://locv.tw.rpi.edu/source/eecs-berkeley-edu/dataset/paper-brox2010eccv-surrogate/version/2014-Feb-28), [named graph view](http://locv.tw.rpi.edu/graph/http/locv.tw.rpi.edu/source/eecs-berkeley-edu/dataset/paper-brox2010eccv-surrogate/version/2014-Feb-28), need to make [cached moseg_dataset.zip](http://locv.tw.rpi.edu/source/eecs-berkeley-edu/file/paper-brox2010eccv-surrogate/version/2014-Feb-28/source/moseg_dataset.zip) and [paper](http://locv.tw.rpi.edu/source/eecs-berkeley-edu/file/paper-brox2010eccv-surrogate/version/2014-Feb-28/manual/brox_eccv10.pdf) more obvious.
    * TODO: needs to pingback to [moseg_dataset.zip](http://locv.tw.rpi.edu/source/lmb-informatik-uni-freiburg-de/file/bms-26-surrogate/version/2014-Feb-28/manual/moseg_dataset.zip).
    * TODO: needs to offer [pingback](http://www.w3.org/TR/prov-aq/#provenance-pingback) and [has_provenance](http://www.w3.org/TR/prov-aq/#resource-accessed-by-http) HTTP Link headers.

### See also

Some pointers to [Data Citation](https://github.com/timrdf/prizms/wiki/Data-Citation).