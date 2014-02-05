Following along with the steps at [Installing Prizms](https://github.com/timrdf/prizms/wiki/Installing-Prizms):

The prereqs:
* Base domain: http://locv.tw.rpi.edu
* Git repo: git@github.com:timrdf/locv.git
* datahub.io entry: http://datahub.io/dataset/locv

Commands:
* `sudo apt-get update; sudo apt-get install curl`
* `cd; bash < <(curl -sL http://purl.org/twc/install/prizms | grep -v "^#..bin/bash$")`

```
opt/prizms/bin/install.sh --me http://tw.rpi.edu/instances/TimLebo --proj-user locv --repos git@github.com:timrdf/locv.git --upstream-ckan --our-base-uri http://locv.tw.rpi.edu --our-source-id us --our-datahub-id locv
```