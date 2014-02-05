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

### What is next?

* [[Datasets]]