# Big image colour deconvolution 

## Installing and running the script
1. Save the .ijm file to the directory.
2. In Fiji, from File > New > Script...

## Settings and thresholds
The key parameters for processing the file are currently at the top of the script 
* `nred`    : the reduction factor used to create the thumbnail file
* `ncol`    : the number of sub images taken in the processing step
* `othresh` : threshold used to detect the outline from the greyscale image
* `gthresh` : threshold to detect total intensity within the image from the white-balanced image
* `bthresh` : threshold to detect the intensity on the brown channel. 

## Processing 