# Big image colour deconvolution 

Here's a visual example of how large images can be processed efficiently:
[[images/reduced.png| ]]
The image is divided up into manageable chunks and the pixels for each sub-image are counted.
The number of pixels are reported in a table as:



## Installing and running the script
1. Save the .ijm file to the directory.
2. In Fiji, from File > New > Script...
3. Open the .ijm file
4. Run the script from script window

## Settings and thresholds
The key parameters for processing the file are currently at the top of the script 
* `nred`    : the reduction factor used to create the thumbnail file
* `ncol`    : the number of sub images taken in the processing step
* `othresh` : threshold used to detect the outline from the greyscale image
* `gthresh` : threshold to detect total intensity within the image from the white-balanced image
* `bthresh` : threshold to detect the intensity on the brown channel. 

## Processing steps
When the script is run the following steps are taken:
1. A thumbnail file is create with each dimension reduced by `nred`.  This contains 4 slices
* reduced version of the raw image
* a greyscale layer
* a white-balanced layer
* the brown channel of interest

2. The reduced image is create by opening full resolution sub-images and down sampling using a median filter.

3. The reduced image is converted to greyscale.  The sample outline is found by:
* Gaussian blurring of 4 pixels
* Threshold of `othresh`
* 4 erosion steps  
The outline threshold is run for high, medium and low settings to give an estimate of the variation. 

4. Image is white-balanced by using the area outside the sample.

5. White-balanced corrected file is deconvolved using the a set of colour coordinates

At this point set of pixel measures are calculated:
* `Total`   : the number of pixels in the sample 
* `Grey_fill` : the number of pixels above `gthresh` in sample area
* `Brown_fill` : the number of pixels above `bthresh` in sample area 

 