Pull the citation network from:

* [CVPR](http://academic.research.microsoft.com/Conference/838/cvpr-computer-vision-and-pattern-recognition?query=CVPR)
* [ICCV](http://academic.research.microsoft.com/Conference/20/iccv-international-conference-on-computer-vision)
* [ECCV](http://academic.research.microsoft.com/Conference/657/eccv-european-conference-on-computer-vision)
* ISWC: 360
* IPAW: 2113
* 2242	PSSS	Practical and Scalable Semantic Systems
* 3	IAWTIC	International Conference on Intelligent Agents, Web Technologiesand Internet Commerce
* 46	ICWE	International Conference on Web Engineering
* 49	ICWS	International Conference on Web Services
* 476	WAIM	Web-Age Information Management
* 487	WES	Web Services, E-Business, and the Semantic Web
* 483	WebDB	International Workshop on the Web and Databases
* 494	WIDM	Web Information and Data Management
* 490	WI	Web Intelligence
* 496	WIIW	Workshop on Information Integration on the Web
* 526	WWW	World Wide Web Conference Series
* 633	DIWeb	Data Integration over the Web
* 1956	ESWS	European Semantic Web Symposium / Conference
* 2499	SWAP	Semantic Web Applications and Perspectives









[API User Manual](http://academic.research.microsoft.com/about/Microsoft%20Academic%20Search%20API%20User%20Manual.pdf)

http://academic.research.microsoft.com/About/Help.htm
* All our APIs come with the standard 200 queries per minute.
* Each API call returns only 100 items per call.

The dataset is available from https://datamarket.azure.com/dataset/mrc/microsoftacademic after you sign up for an Azure account and "buy" the free subscription to the dataset.

[A Comparison of Article Search APIs via Blinded Experiment and Developer Review](http://journal.code4lib.org/articles/7738)

### Dataset overlap with cv-foundation.org

* [[cv foundation]] contains information about CVPR 2013-2015 and ICCV 2013.
* MAS has CVPR 1983-2014 and ICCV 1986-2013.
* That leaves us with an intersection of CVPR 2013-2014 and ICCV 2013.

Who cites whom?
* [et al. and Seversky's 2011 "Reshaping 3D..."](http://ieeexplore.ieee.org/xpls/abs_all.jsp?arnumber=5771436) cites [Savran's 2010 "Facial action..."](http://dx.doi.org/10.1109/CVPRW.2010.5543263).
* == `mas:39263731` cites `mas:50919688`

`cvpr_00007.json` contains all of `"Year": 2010,`; `cvpr_00007.json[9320:9450]` is the paper from the venue with MAS ID `50919688`.

```
 9320                 {
 9321                     "Abstract": "In human facial behavioral analysis, Action Unit (AU) coding is a powerful instrument to cope with the diversity of facial expressions. Almost all of the work in the lite
      rature for facial action recognition is based on 2D camera images. Given the performance limitations in AU detection with 2D data, 3D facial surface information appears as a viable alternative. 3D system
      s",
 9322                     "Author": [
 9323                         {
 9324                             "Affiliation": null,
 9325                             "CitationCount": 0,
 9326                             "DisplayPhotoURL": null,
 9327                             "FirstName": "Arman",
 9328                             "GIndex": 0,
 9329                             "HIndex": 0,
 9330                             "HomepageURL": null,
 9331                             "ID": 3596951,
 9332                             "LastName": "Savran",

 9374                     "Conference": {
 9375                         "CFP": null,
 9376                         "CitationCount": 0,
 9377                         "EndYear": 0,
 9378                         "FullName": "Computer Vision and Pattern Recognition",
 9379                         "HomepageURL": null,
 9380                         "ID": 838,

 9387                     "DOI": "10.1109/CVPRW.2010.5543263",


 9392                     "ID": 50919688,

 9445                     "ReferenceCount": 17,
 9446                     "Title": "Facial action unit detection: 3D versus 2D modality",
```

* `http://dx.doi.org/10.1109/CVPRW.2010.5543263` via google / ieeexplorer
* `................./10.1109/CVPRW.2010.5543263` via the json


`grep '"Year":' automatic/cvpr/*.json | awk '{print $3}' | sort -u` gives years 1983-2014.


`automatic/cvpr/references/50919688/references_00000.json` lists and describes the 17 papers that `mas:50919688` (i.e. [Savran's 2010 "Facial action..."](http://dx.doi.org/10.1109/CVPRW.2010.5543263)) cites:

```
        "Publication": {
            "EndIdx": 17,
            "Result": [
                {
                    "Abstract": "This paper presents a completely automated facial action and facial expression recognition system using 2D+3D images recorded in real-time by a structured light sensor. It is b
ased on local feature tracking and rule-based classification of geometric, appearance and surface curvature measurements. Several experiments conducted under relatively non-controlled conditions demonstrate th
e accuracy and robustness of the approach.",
                    "Author": [
                        {
                            "Affiliation": null,
                            "CitationCount": 0,
                            "DisplayPhotoURL": null,
                            "FirstName": "Filareti",
                            "GIndex": 0,
                            "HIndex": 0,
                            "HomepageURL": null,
                            "ID": 3424706,
                            "LastName": "Tsalakanidou",
```

### PDF of citing Sarvan

`mas:51098557` cites another one of Sarvan's paper (from `source/cvpr/papers/51098557_words.txt`):

```
[18] A. Savran, N. AlyE`uz, H. Dibeklio^glu, O. CE" eliktutan,

B. GE`okberk, B. Sankur, and L. Akarun. Bosphorus database
for 3D face analysis. In First COST 2101 Workshop on Biometrics and Identity Management, May 2008. 49
```

That paper (which is [in citseerx](http://citeseerx.ist.psu.edu/viewdoc/summary?doi=10.1.1.214.6819)) is described in `automatic/cvpr/cvpr_00003.json` with `"ID": 51098557` but unfortunately MAS didn't seem to find any citations to it `automatic/cvpr/citations/51098557/citations_00000.json`

### Most cited with a PDF

The most cited publication that we have a PDF for: `mas:39261415` (in `automatic/cvpr/cvpr_00005.json`)

### (1/3) Conference Proceeding listing

`./automatic/cvpr/cvpr_00005.json`

```
{
    "Abstract": "Distance metric learning plays an important role in many vision problems. Previous work of quadratic Mahalanobis metric learning usually needs to solve a semidefinite programming (SDP) problem. A standard interiorpoint SDP solver has a complexity of O(D 6:5 ) (with D the dimension of input data), and can only solve problems up to a few thousand variables. Since the number", 
    "Author": [
        {
            "Affiliation": null, 
            "CitationCount": 0, 
            "DisplayPhotoURL": null, 
            "FirstName": "Chunhua", 
            "GIndex": 0, 
            "HIndex": 0, 
            "HomepageURL": null, 
            "ID": 3407483, 
            "LastName": "Shen", 
            "MiddleName": "", 
            "NativeName": null, 
            "PublicationCount": 0, 
            "ResearchInterestDomain": null, 
            "__type": "Author:http://research.microsoft.com"
        }, 
        {
            "Affiliation": null, 
            "CitationCount": 0, 
            "DisplayPhotoURL": null, 
            "FirstName": "Junae", 
            "GIndex": 0, 
            "HIndex": 0, 
            "HomepageURL": null, 
            "ID": 3827112, 
            "LastName": "Kim", 
            "MiddleName": "", 
            "NativeName": null, 
            "PublicationCount": 0, 
            "ResearchInterestDomain": null, 
            "__type": "Author:http://research.microsoft.com"
        }, 
        {
            "Affiliation": null, 
            "CitationCount": 0, 
            "DisplayPhotoURL": null, 
            "FirstName": "Lei", 
            "GIndex": 0, 
            "HIndex": 0, 
            "HomepageURL": null, 
            "ID": 52946741, 
            "LastName": "Wang", 
            "MiddleName": "", 
            "NativeName": null, 
            "PublicationCount": 0, 
            "ResearchInterestDomain": null, 
            "__type": "Author:http://research.microsoft.com"
        }
    ], 
    "CitationContext": [], 
    "CitationCount": 0, 
    "Conference": {
        "CFP": null, 
        "CitationCount": 0, 
        "EndYear": 0, 
        "FullName": "Computer Vision and Pattern Recognition", 
        "HomepageURL": null, 
        "ID": 838, 
        "PublicationCount": 0, 
        "ResearchInterestDomain": null, 
        "ShortName": "CVPR", 
        "StartYear": 0, 
        "__type": "Conference:http://research.microsoft.com"
    }, 
    "DOI": "10.1109/CVPR.2011.5995447", 
    "FullVersionURL": [
        "http://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=05995447", 
        "http://ieeexplore.ieee.org/xpls/abs_all.jsp?arnumber=5995447"
    ], 
    "ID": 51108058, 
    "Journal": null, 
    "Keyword": [
        {
            "CitationCount": 0, 
            "ID": 10495, 
            "Name": "Distance Metric Learning", 
            "PublicationCount": 0, 
            "__type": "Keyword:http://research.microsoft.com"
        }, 
        {
            "CitationCount": 0, 
            "ID": 18070, 
            "Name": "High Dimensionality", 
            "PublicationCount": 0, 
            "__type": "Keyword:http://research.microsoft.com"
        }, 
        {
            "CitationCount": 0, 
            "ID": 36989, 
            "Name": "semidefinite program", 
            "PublicationCount": 0, 
            "__type": "Keyword:http://research.microsoft.com"
        }, 
        {
            "CitationCount": 0, 
            "ID": 60235, 
            "Name": "Learning Problems", 
            "PublicationCount": 0, 
            "__type": "Keyword:http://research.microsoft.com"
        }
    ], 
    "ReferenceCount": 20, 
    "Title": "A scalable dual approach to semidefinite metric learning", 
    "Type": 1, 
    "Year": 2011, 
    "__type": "Publication:http://research.microsoft.com"
}
```

### (2/3) Citation of publication listing

from `automatic/cvpr/citations/50919688/citations_00000.json`

```
{
                    "Abstract": "D face scans have been widely used for face modeling and face analysis. Due to the fact that face scans provide variable point clouds across frames, they may not capture complete facial data or miss point-to-point correspondences across various facial scans, thus causing difficulties to use such data for analysis. This paper presents an efficient approach to represent facial shapes", 
                    "Author": [
                        {
                            "Affiliation": null, 
                            "CitationCount": 0, 
                            "DisplayPhotoURL": null, 
                            "FirstName": "Yanhui", 
                            "GIndex": 0, 
                            "HIndex": 0, 
                            "HomepageURL": null, 
                            "ID": 53644902, 
                            "LastName": "Huang", 
                            "MiddleName": "", 
                            "NativeName": null, 
                            "PublicationCount": 0, 
                            "ResearchInterestDomain": null, 
                            "__type": "Author:http://research.microsoft.com"
                        }, 
                        {
                            "Affiliation": null, 
                            "CitationCount": 0, 
                            "DisplayPhotoURL": null, 
                            "FirstName": "Xing", 
                            "GIndex": 0, 
                            "HIndex": 0, 
                            "HomepageURL": null, 
                            "ID": 1370505, 
                            "LastName": "Zhang", 
                            "MiddleName": "", 
                            "NativeName": null, 
                            "PublicationCount": 0, 
                            "ResearchInterestDomain": null, 
                            "__type": "Author:http://research.microsoft.com"
                        }, 
                        {
                            "Affiliation": null, 
                            "CitationCount": 0, 
                            "DisplayPhotoURL": null, 
                            "FirstName": "Yangyu", 
                            "GIndex": 0, 
                            "HIndex": 0, 
                            "HomepageURL": null, 
                            "ID": 12626810, 
                            "LastName": "Fan", 
                            "MiddleName": "", 
                            "NativeName": null, 
                            "PublicationCount": 0, 
                            "ResearchInterestDomain": null, 
                            "__type": "Author:http://research.microsoft.com"
                        }, 
                        {
                            "Affiliation": null, 
                            "CitationCount": 0, 
                            "DisplayPhotoURL": null, 
                            "FirstName": "Lijun", 
                            "GIndex": 0, 
                            "HIndex": 0, 
                            "HomepageURL": null, 
                            "ID": 3357910, 
                            "LastName": "Yin", 
                            "MiddleName": "", 
                            "NativeName": null, 
                            "PublicationCount": 0, 
                            "ResearchInterestDomain": null, 
                            "__type": "Author:http://research.microsoft.com"
                        }, 
                        {
                            "Affiliation": null, 
                            "CitationCount": 0, 
                            "DisplayPhotoURL": null, 
                            "FirstName": "Lee", 
                            "GIndex": 0, 
                            "HIndex": 0, 
                            "HomepageURL": null, 
                            "ID": 6145810, 
                            "LastName": "Seversky", 
                            "MiddleName": "M.", 
                            "NativeName": null, 
                            "PublicationCount": 0, 
                            "ResearchInterestDomain": null, 
                            "__type": "Author:http://research.microsoft.com"
                        }, 
                        {
                            "Affiliation": null, 
                            "CitationCount": 0, 
                            "DisplayPhotoURL": null, 
                            "FirstName": "Tao", 
                            "GIndex": 0, 
                            "HIndex": 0, 
                            "HomepageURL": null, 
                            "ID": 11558388, 
                            "LastName": "Lei", 
                            "MiddleName": "", 
                            "NativeName": null, 
                            "PublicationCount": 0, 
                            "ResearchInterestDomain": null, 
                            "__type": "Author:http://research.microsoft.com"
                        }, 
                        {
                            "Affiliation": null, 
                            "CitationCount": 0, 
                            "DisplayPhotoURL": null, 
                            "FirstName": "Weijun", 
                            "GIndex": 0, 
                            "HIndex": 0, 
                            "HomepageURL": null, 
                            "ID": 34061877, 
                            "LastName": "Dong", 
                            "MiddleName": "", 
                            "NativeName": null, 
                            "PublicationCount": 0, 
                            "ResearchInterestDomain": null, 
                            "__type": "Author:http://research.microsoft.com"
                        }
                    ], 
                    "CitationContext": [], 
                    "CitationCount": 0, 
                    "Conference": {
                        "CFP": null, 
                        "CitationCount": 0, 
                        "EndYear": 0, 
                        "FullName": "IEEE International Conference on Automatic Face and Gesture Recognition", 
                        "HomepageURL": null, 
                        "ID": 699, 
                        "PublicationCount": 0, 
                        "ResearchInterestDomain": null, 
                        "ShortName": "FGR", 
                        "StartYear": 0, 
                        "__type": "Conference:http://research.microsoft.com"
                    }, 
                    "DOI": "10.1109/FG.2011.5771436", 
                    "FullVersionURL": [
                        "http://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=05771436", 
                        "http://ieeexplore.ieee.org/xpls/abs_all.jsp?arnumber=5771436", 
                        "http://dx.doi.org/10.1109/FG.2011.5771436", 
                        "http://www.informatik.uni-trier.de/~ley/db/conf/fgr/fg2011.html#HuangZFYSLD11"
                    ], 
                    "ID": 39263731, 
                    "Journal": null, 
                    "Keyword": [
                        {
                            "CitationCount": 0, 
                            "ID": 60, 
                            "Name": "3d model", 
                            "PublicationCount": 0, 
                            "__type": "Keyword:http://research.microsoft.com"
                        }, 
                        {
                            "CitationCount": 0, 
                            "ID": 13570, 
                            "Name": "Face Modeling", 
                            "PublicationCount": 0, 
                            "__type": "Keyword:http://research.microsoft.com"
                        }, 
                        {
                            "CitationCount": 0, 
                            "ID": 13584, 
                            "Name": "Facial Expression Analysis", 
                            "PublicationCount": 0, 
                            "__type": "Keyword:http://research.microsoft.com"
                        }, 
                        {
                            "CitationCount": 0, 
                            "ID": 13585, 
                            "Name": "Facial Expression Recognition", 
                            "PublicationCount": 0, 
                            "__type": "Keyword:http://research.microsoft.com"
                        }, 
                        {
                            "CitationCount": 0, 
                            "ID": 16129, 
                            "Name": "Generic Model", 
                            "PublicationCount": 0, 
                            "__type": "Keyword:http://research.microsoft.com"
                        }, 
                        {
                            "CitationCount": 0, 
                            "ID": 18720, 
                            "Name": "Hybrid Approach", 
                            "PublicationCount": 0, 
                            "__type": "Keyword:http://research.microsoft.com"
                        }, 
                        {
                            "CitationCount": 0, 
                            "ID": 31547, 
                            "Name": "Point Cloud", 
                            "PublicationCount": 0, 
                            "__type": "Keyword:http://research.microsoft.com"
                        }, 
                        {
                            "CitationCount": 0, 
                            "ID": 38775, 
                            "Name": "Solid Modeling", 
                            "PublicationCount": 0, 
                            "__type": "Keyword:http://research.microsoft.com"
                        }, 
                        {
                            "CitationCount": 0, 
                            "ID": 40897, 
                            "Name": "Surface Reconstruction", 
                            "PublicationCount": 0, 
                            "__type": "Keyword:http://research.microsoft.com"
                        }, 
                        {
                            "CitationCount": 0, 
                            "ID": 41982, 
                            "Name": "Three Dimensional", 
                            "PublicationCount": 0, 
                            "__type": "Keyword:http://research.microsoft.com"
                        }, 
                        {
                            "CitationCount": 0, 
                            "ID": 66526, 
                            "Name": "Point To Point", 
                            "PublicationCount": 0, 
                            "__type": "Keyword:http://research.microsoft.com"
                        }
                    ], 
                    "ReferenceCount": 27, 
                    "Title": "Reshaping 3D facial scans for facial appearance modeling and 3D facial expression analysis", 
                    "Type": 1, 
                    "Year": 2011, 
                    "__type": "Publication:http://research.microsoft.com"
                }
```

### (3/3) Publication listing's references

from `automatic/cvpr/references/50919688/references_00000.json`

```
{
                    "Abstract": "This paper presents a completely automated facial action and facial expression recognition system using 2D+3D images recorded in real-time by a structured light sensor. It is based on local feature tracking and rule-based classification of geometric, appearance and surface curvature measurements. Several experiments conducted under relatively non-controlled conditions demonstrate the accuracy and robustness of the approach.", 
                    "Author": [
                        {
                            "Affiliation": null, 
                            "CitationCount": 0, 
                            "DisplayPhotoURL": null, 
                            "FirstName": "Filareti", 
                            "GIndex": 0, 
                            "HIndex": 0, 
                            "HomepageURL": null, 
                            "ID": 3424706, 
                            "LastName": "Tsalakanidou", 
                            "MiddleName": "", 
                            "NativeName": null, 
                            "PublicationCount": 0, 
                            "ResearchInterestDomain": null, 
                            "__type": "Author:http://research.microsoft.com"
                        }, 
                        {
                            "Affiliation": null, 
                            "CitationCount": 0, 
                            "DisplayPhotoURL": null, 
                            "FirstName": "Sotiris", 
                            "GIndex": 0, 
                            "HIndex": 0, 
                            "HomepageURL": null, 
                            "ID": 746641, 
                            "LastName": "Malassiotis", 
                            "MiddleName": "", 
                            "NativeName": null, 
                            "PublicationCount": 0, 
                            "ResearchInterestDomain": null, 
                            "__type": "Author:http://research.microsoft.com"
                        }
                    ], 
                    "CitationContext": [], 
                    "CitationCount": 7, 
                    "Conference": null, 
                    "DOI": "10.1016/j.patcog.2009.12.009", 
                    "FullVersionURL": [
                        "http://linkinghub.elsevier.com/retrieve/pii/S0031320309004786", 
                        "http://www.sciencedirect.com/science/article/pii/S0031320309004786", 
                        "http://dx.doi.org/10.1016/j.patcog.2009.12.009", 
                        "http://www.informatik.uni-trier.de/~ley/db/journals/pr/pr43.html#TsalakanidouM10"
                    ], 
                    "ID": 13317894, 
                    "Journal": {
                        "CitationCount": 0, 
                        "EndYear": 0, 
                        "FullName": "Pattern Recognition", 
                        "HomepageURL": null, 
                        "ID": 418, 
                        "ISSN": null, 
                        "PublicationCount": 0, 
                        "ResearchInterestDomain": null, 
                        "ShortName": "PR", 
                        "StartYear": 0, 
                        "__type": "Journal:http://research.microsoft.com"
                    }, 
                    "Keyword": [
                        {
                            "CitationCount": 0, 
                            "ID": 13576, 
                            "Name": "Face Tracking", 
                            "PublicationCount": 0, 
                            "__type": "Keyword:http://research.microsoft.com"
                        }, 
                        {
                            "CitationCount": 0, 
                            "ID": 13583, 
                            "Name": "Facial Expression", 
                            "PublicationCount": 0, 
                            "__type": "Keyword:http://research.microsoft.com"
                        }, 
                        {
                            "CitationCount": 0, 
                            "ID": 13585, 
                            "Name": "Facial Expression Recognition", 
                            "PublicationCount": 0, 
                            "__type": "Keyword:http://research.microsoft.com"
                        }, 
                        {
                            "CitationCount": 0, 
                            "ID": 23223, 
                            "Name": "Local Features", 
                            "PublicationCount": 0, 
                            "__type": "Keyword:http://research.microsoft.com"
                        }, 
                        {
                            "CitationCount": 0, 
                            "ID": 40486, 
                            "Name": "Structured Light", 
                            "PublicationCount": 0, 
                            "__type": "Keyword:http://research.microsoft.com"
                        }, 
                        {
                            "CitationCount": 0, 
                            "ID": 47580, 
                            "Name": "Action Unit", 
                            "PublicationCount": 0, 
                            "__type": "Keyword:http://research.microsoft.com"
                        }, 
                        {
                            "CitationCount": 0, 
                            "ID": 67078, 
                            "Name": "Rule Based", 
                            "PublicationCount": 0, 
                            "__type": "Keyword:http://research.microsoft.com"
                        }, 
                        {
                            "CitationCount": 0, 
                            "ID": 68078, 
                            "Name": "Real Time", 
                            "PublicationCount": 0, 
                            "__type": "Keyword:http://research.microsoft.com"
                        }
                    ], 
                    "ReferenceCount": 12, 
                    "Title": "Real-time 2D+3D facial action and expression recognition", 
                    "Type": 1, 
                    "Year": 2010, 
                    "__type": "Publication:http://research.microsoft.com"
                }
```