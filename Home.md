# Big image colour deconvolution 

Here's a visual example of how large images can be processed efficiently:
[[images/reduced.png| ]]
The image is divided up into manageable chunks and the pixels for each sub-image are counted.
The number of pixels are reported in a table as:
`id  Total_lo   Total_mid  Total_hi   Grey_fill_lo  Grey_fill_mid  Grey_fill_hi  Brown_fill_lo  Brown_fill_mid  Brown_fill_hi
1   A0         10515125   10558125   10610675      4548149        5067423       5473491        276476          301098         320590
2   A1         17340900   17393275   17432800      8318051        9249059       10004696       1048764         1134616        1202787
3   A2         13918200   13954075   14002125      3637551        4072103       4426528        64555           71535          77243
4   A3         7158925    7176050    7194700       2871541        3239482       3535243        80931           90147          97523
5   A4         0          0          0             0              0             0              0               0              0
6   B0         14202050   14324575   14437600      7695763        8491537       9088838        515035          566658         608111
7   B1         18211875   18211875   18211875      9260830        10241380      10998131       757283          823961         877010
8   B2         18211875   18211875   18211875      5115408        5722769       6209959        107002          120278         131117
9   B3         8965000    9048375    9113100       3488768        3925586       4271325        134615          149623         161908
10  B4         0          0          0             0              0             0              0               0              0
11  C0         9705725    9775250    10066650      4890421        5380546       5753968        252383          279204         301437
12  C1         18211875   18211875   18211875      9031331        10085553      10918419       1087879         1192129        1277120
13  C2         15172275   15386950   15586475      4665530        5196603       5614859        163473          181734         196596
14  C3         17192750   17224725   17262275      5765920        6388370       6879388        130496          146507         159668
15  C4         10570850   10595225   10621575      2284024        2529367       2722227        10321           11769          12889
16  D0         3666400    3699225    3746700       1039856        1134809       1207476        1352            1796           2161
17  D1         16083625   16125850   16163475      3958060        4401002       4755580        21616           25815          29465
18  D2         18211875   18211875   18211875      5617700        6294890       6843768        65094           75088          83834
19  D3         18211875   18211875   18211875      9285855        10365305      11222906       929019          1026107        1105762
20  D4         14859450   14884600   14908425      4707628        5182910       5541722        49361           56216          61496
21  E0         0          0          0             0              0             0              0               0              0
22  E1         2534575    2545700    2560300       541298         601065        649441         194             296            404
23  E2         10336825   10374700   10414750      2414811        2688805       2903639        17093           19748          21990
24  E3         15688725   15755600   15791300      5991979        6639077       7127052        152366          170785         186079
25  E4         7130575    7168875    7206025       1881591        2080372       2233176        842             1075           1347
26  Summed     286101350  287050550  288178325     107012065      118978013     128381832      5866150         6446185        6916537
27  Downsized  286101350  287050550  288178325     109823725      122118150     131698650      5910700         6501675        6977950
28  Thresh     190        200        210           186            190           193            186             190            193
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

 