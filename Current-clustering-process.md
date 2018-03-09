Global view of an event in HGCAL:
![Global view of an event in HGCAL](https://github.com/grasseau/HAhRD/blob/master/Documentation/snapshot-xyz-ener.png)

The current clustering is based on an image processing algorithm which basically computes the local density and the minimum distance between the considered point and any other points with higher density [see for more here](http://science.sciencemag.org/content/344/6191/1492.full) (not mandatory for GSOC'18) . To determine quickly the neighboring points of a position in the hexagonal mesh, a KD-tree is implemented. 

The main routine can be found [here](https://github.com/CMS-HGCAL/cmssw/blob/91X/RecoLocalCalo/HGCalRecAlgos/src/HGCalImagingAlgo.cc#L67)

