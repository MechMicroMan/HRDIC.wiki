## Step by step instructions on using ImageJ to align images and then DaVis to produce displacement maps



## Fiji image stiching

https://fiji.sc/

To stitch images with Fiji, use Plugins -> Stitching -> Grid/Collection Stitching

## Fiji image alignment

To align images with Fiji, import images one-by-one (in the correct order). Then click Image -> Stack -> Images to Stack. Then click Plugins -> Registration -> Linear Stack Alignment with SIFT. For best results, increase maximum image size to 2048px. The expected transformation is Rigid (i.e. translation and rotation).

## DaVis

Typically, an FFT method is used, decreasing window size from 1024x1024 to the window size of interest. The error in Exx will increase as the window size is decresed, so an error analysis should be carried out to determine the optimal sub-window size.

## DataAnalysisUtilities (MacOS)

Our in-house data analysis package - https://github.com/MechMicroMan/DataAnalysisUtilities

1. Download the package from the link above, and place in a directory

2. Install Anaconda from here - https://www.anaconda.com/download/

3. Put this file (https://www.dropbox.com/s/zntvsnfbrbm12k2/10-addToPath.py?dl=0) in the ~/.ipython/profile_default/startup/ directory, changing the path in the file to the location in which you placed DataAnalysisUtilities in Step 1

4. Run the following commands in Terminal to install packages required by DataAnalysisUtilites

pip install peakutils

5. To run the tool, use the command:

jupyter notebook

then browse to the DataAnalysisUtilities directory and select the notebook (.ipynb file)

## Git

Git is version control software to track changes to files/code. The university runs a course on the basics and notes from the course are available here: [http://gcapes.github.io/git-course/](http://gcapes.github.io/git-course/).