# Big image colour deconvolution 

Here's a visual example of how large images can be processed efficiently:
[[images/reduced.png| ]]
The image is divided up into manageable chunks and the pixels for each sub-image are counted.
The number of pixels are reported in a table as:
`id  Total_lo   Total_mid  Total_hi   Grey_fill_lo  Grey_fill_mid  Grey_fill_hi  Brown_fill_lo  Brown_fill_mid  Brown_fill_hi`
`1   A0         10515125   10558125   10610675      4548149        5067423       5473491        276476          301098         320590`
`2   A1         17340900   17393275   17432800      8318051        9249059       10004696       1048764         1134616        1202787`
...
`26  Summed     286101350  287050550  288178325     107012065      118978013     128381832      5866150         6446185        6916537`
`27  Downsized  286101350  287050550  288178325     109823725      122118150     131698650      5910700         6501675        6977950`
`28  Thresh     190        200        210           186            190           193            186             190            193
`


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

 