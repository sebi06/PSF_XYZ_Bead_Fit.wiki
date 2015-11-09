**Welcome to the PSF_XYZ_Bead_Fit wiki!**

This project was created to simplify the image quality control of microscopes using fluorescent beads. The idea is to acquire a Z-Stack with one or more channels on a microscope of your choice.  

To import the image data **python-bioformats** (python wrapper for the BioFormats library) is used and the rest is a mixture of **numpy, scipy, scikit-image, visvis** and some other beautiful python tools.  

***

The crucial steps are:

* Read the z-stack via BioFormats using python-bioformats.
* Define detection parameters for the selected channel.
* Find the brightest voxel and extract the corresponding XY-plane from Z-Stack.
* Detect all peaks within the extracted XY-plane using scikit-image toolbox.
* Extract the Z-profile at every detected peak position.
* Determine the brightest XY-plane for every peak separately.
* Cutout stack at every detected peak position.
* Do 2D-Gauss fit for every peak to determine FWHM-XY.
* Do 1D-Gauss fit for every Z-Profile to determine FWHM-Z.
* Displays PSF OrthoView and PSF volume for the average PSF = sum of all detected PSFs.
* Displays overview image with all detected peaks and 2D fit from randomly selected peak.
* Optional - Write results to excel sheet (currently only XLS).
* Optional - Save output graphics as PNGs.

Have fun trying it out and improving it.