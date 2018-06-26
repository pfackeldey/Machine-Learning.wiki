# Get your software and tools ready!

## Machine Learning Framework

Clone or fork this repo:

* `git clone git@github.com:CMSAachen3B/Machine-Learning.git`  

Setup of this framework is described [here](https://github.com/CMSAachen3B/Machine-Learning/blob/master/README.md#setup)

## Latino Framework

Full setup for 13TeV data is described [here](https://github.com/latinos/setup/blob/13TeV/README.md)

Afterwards replace PlotConfigurations repository in `$CMSSW_BASE/src` with:  

* `git clone git@github.com:pfackeldey/PlotsConfigurations.git`

Afterwards make a clean build in `$CMSSW_BASE/src` with `scramv1 b clean; scramv1 b`!

## Combine Framework

Full setup is described [here](https://twiki.cern.ch/twiki/bin/viewauth/CMS/SWGuideHiggsAnalysisCombinedLimit#ROOT6_SLC6_release_CMSSW_7_4_X) for CMSSW_7_4_7. Use git tag `v6.3.2` instead of `v6.3.1`.  
Afterwards get CH in the `$CMSSW_BASE/src` directory:
  
* `git clone git@github.com:DennRoy/CombineHarvester.git`  

Afterwards make a clean build in `$CMSSW_BASE/src` with `scramv1 b clean; scramv1 b`!