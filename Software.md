## Fiji image stiching

https://fiji.sc/

To stitch images with Fiji, Plugins -> Stitching -> Grid/Collection Stitching

## Fiji image alignment

To align images with Fiji, import images one-by-one (in the correct order). Then click Image -> Stack -> Images to Stack. Then click Plugins -> Registration -> Linear Stack Alignment with SIFT. For best results, increase maximum image size to 2048px. The expected transformation is Rigid (i.e. translation and rotation).

## DaVis

Typically, an FFT method is used, decreasing window size from 1024x1024 to the window size of interest.