# Choosing parameters

It is recommended to test the GAT segmentation on representative images of neurons first before running the workflow. This is to ensure that the segmentation is accurate.

## Determining pixel size
 The StarDist models are trained to detect neurons of a certain pixel size. 
If you have a large image, you can crop it and test a small region. 

* Ensure your images are calibrated. Open your images in FIJI and go to `Image` -> `Properties` on the FIJI menu. 

![calibration](https://github.com/pr4deepr/GutAnalysisToolbox/blob/main/wiki_images/15_Gcalibration.png)

It should state the pixel width and height in microns. If not, please enter this manually. GAT will only properly if this information is entered.

* Go to `GAT` -> `Tools` -> `Test segmentation`

![calibration](https://github.com/pr4deepr/GutAnalysisToolbox/blob/main/wiki_images/16_Test_seg.png)

For this example, one of the [sample images](https://github.com/pr4deepr/GutAnalysisToolbox/tree/main/Sample%20Images) will be: 181107_ms_distal_colon_nNOS_GFAP_Hu_40X.tif

Channel 3 is “Hu” labelling of the neuronal soma.
* Click on `Browse`, navigate to the image and click OK. 

_Tip_: If you already have an image open, you can tick the box `Image_already_open`.

![test_seg](https://github.com/pr4deepr/GutAnalysisToolbox/blob/main/wiki_images/17_Test_seg.png)

* As we are testing pixel size, select `Use pixel size`.
* As a start, its recommended to test 0.568 pixels/um as this was the pixel size of the images the stardist enteric neuron models were trained on. Enter the same value for minimum and maximum value to test only one pixel size. 
* Keep the rest as shown in the image above. 
* Click OK and it will open the image. As it’s a multichannel image, it will ask you to verify the channels so you can choose your channel of interest in the subsequent prompt.

![test_seg](https://github.com/pr4deepr/GutAnalysisToolbox/blob/main/wiki_images/18_Test_seg.png)

* Moving the slider on the bottom will cycle through the 3 channels. Hu is in channel 3. 

* Enter 3 in the next box and click OK.

![test_seg](https://github.com/pr4deepr/GutAnalysisToolbox/blob/main/wiki_images/19_Test_seg.png)

It will now perform segmentation of the neurons using the settings entered above. As we are only testing one pixel size: 0.568 um/pixel, we will get one resulting image with ROIs overlaid on it. 

![test_seg](https://github.com/pr4deepr/GutAnalysisToolbox/blob/main/wiki_images/20_Test_seg.png)


Keep in mind that this image has been resized and segmentation performed on this image to obtain the ROIs. Use this step to zoom into the image and verify the segmentation is working. If you’re not happy, you can test a range of values. 
If you’d like to test a range of values, close all the images and rerun “Test Segmentation”.  In the dialog box, enter the minimum and max values. Here I’m testing 0.45, 0.5, 0.55, 0.6, 0.65, 0.7 and 0.75. For this, I’ve entered
   - Minimum value: 0.45
   - Maximum value: 0.75
   - Increment step/s: 0.05 
Click OK and enter channel 3 as above in the next prompt.

* This will yield a series of images with different pixel sizes and the resulting segmentation overlaid. 

![test_seg](https://github.com/pr4deepr/GutAnalysisToolbox/blob/main/wiki_images/22_Test_seg.png)

* The pixel size used will be in the image name. You can check the Log window to see the number of objects for each pixel size. It is recommended to test this on images you may have already counted or small regions manually analysed to verify the accuracy.


## Pixel size recommendations

As a rule of thumb, 
   - if using the default of 0.568 is not detecting smaller neurons and ROIs are being merged, reduce the pixel size. 
   - if the default value is splitting cells, then increase the pixel size.

For `adult mouse neurons`, > 4 weeks, if the tissue is stretched well, a value of `0.568` works well. If the tissue isn’t stretched well and the cells overlap, then reducing the pixel size to 0.5 or even 0.45 worked well. 
For `adult human enteric neurons`, a pixel size of `0.9` works well. 

The merging or splitting of cells can affect the cell counts, so please make sure you try the above on several images before settling on a value. Fig. 5A and 5B of the GAT paper illustrates the error in cell counts if inaccurate pixel sizes were chosen. 


## Testing segmentation on a tilescan/large image

* Open a large tilescan image in FIJI. You can select `Tilescan_GAT_ms_distal_colon_MP_hu.tif` from the sample images. Select the rectangle tool and draw a rectangle around region you’d like to test the segmentation.

![seg_large](https://github.com/pr4deepr/GutAnalysisToolbox/blob/main/wiki_images/23_test_large.png)

* Right click outside the ROI, click duplicate followed by OK and you will get just that region as a separate image.
* Go to `GAT` -> `Tools` -> `Test segmentation`. 
* As the image is already open, tick `Image_already_open`.

* Use the following settings:

![seg_large](https://github.com/pr4deepr/GutAnalysisToolbox/blob/main/wiki_images/24_test_large.png)

* Click OK. It will ask you to select the image as we selected the image already open box. Select the cropped image and click OK.
* It will now cycle through the pixel sizes, resize the images and run segmentation on them. 
* In the Log window, you will see the no of detected objects at each pixel size:

![seg_large](https://github.com/pr4deepr/GutAnalysisToolbox/blob/main/wiki_images/25_test_large.png)


## Determining Probability and Overlap Threshold

The other parameters that can be adjusted within GAT is the “Probability” and “Overlap Threshold” of the StarDist segmentation. 

### Probability (Default: 0.5)
Lowering this value will help in detecting low stained cells or dim areas. However, it can also pick up background or false positives. Increasing this value will reduce the number of detected cells and keep bright objects...

### Overlap Threshold (Default: 0.3)
Lowering this value will increase detection of overlapping cells, but it may start detecting more cells where there aren’t. It is recommended to lower this if the tissue isn’t stretched well and cells are on top of each other.  Increasing this will lower the number of overlapping cells detected. 

The reality is that if the tissue is not stretched properly and you cannot differentiate between cells by eye, then it is unlikely that GAT will be able to detect cells accurately in a 2D image. This is particularly the case if the cells are overlapping heavily.


***

# Analysing number of neurons 

Neurons can be detected in a field of view as long as the cells are stained with Hu, a pan neuronal marker that labels the cell soma. The workflow below will show you how to analyze the number of neurons. 

Sample image used for example below: [GFAP/Hu](https://github.com/pr4deepr/GutAnalysisToolbox/blob/main/Sample%20Images/181107_ms_distal_colon_GFAP_Hu_40X.tif)

* Select GAT -> Analyze Neurons (Hu only)

![gat_neuron_tut_1](https://github.com/pr4deepr/GutAnalysisToolbox/blob/main/wiki_images/analysing_no_neurons/26_no_neurons_.png)

* For this image, 
  - Channel 1: GFAP
  - Channel 3: Hu

* As we are only interested in the number of neurons, we enter the channel number for Hu. If you do not know, enter NA into the field. You will have the option for entering it earlier, however, it is easier to prefill information as much as possible. 

![gat_neuron_tut_1](https://github.com/pr4deepr/GutAnalysisToolbox/blob/main/wiki_images/analysing_no_neurons/27_no_neurons_.png)

* We will use the default pixel size, probability and overlap threshold values. Click OK when done.
* GAT will open the image and run the segmentation after which you will get the prompt below.

![gat_neuron_tut_1](https://github.com/pr4deepr/GutAnalysisToolbox/blob/main/wiki_images/analysing_no_neurons/28_no_neurons_.png)

* You can use this step to add or delete ROIs from the ROI Manager as you please. Once you are done, click OK.
* Once the analysis is complete, you will have a folder called “Analysis” within which there will be a subfolder with the name of the image you analysed. This will contain:
 - Table with no. of neurons
 - ROI Manager with neuron outlines
 - Label image where each neuron is an individual colour.

![gat_neuron_tut_1](https://github.com/pr4deepr/GutAnalysisToolbox/blob/main/wiki_images/analysing_no_neurons/29_no_neurons_.png)

# Segmenting ganglia

In the above image, we had GFAP in channel 1 which can be used to detect the ganglia. This can be used to determine the no of ganglia and cells per ganglia. 

* To do this, select `Analyse Neurons (Hu only`) and make sure you tick `Cell_counts_per_ganglia`. Choose `DeepImageJ `and enter the channel number for GFAP in the box. 

_Tip_: It doesn’t have to be GFAP, it could be any channel that labels the neuron or glial fibres and/or soma. As long as you have a combination of Hu and a “ganglia” marker, you should be able to segment the ganglia. 

![ganglia_seg](https://github.com/pr4deepr/GutAnalysisToolbox/blob/main/wiki_images/Cell_per_ganglia/30_Cell_per_ganglia_.png)

* Click OK and follow the same procedure as neuronal segmentation. 
* As we selected to count cells per ganglia, deepImageJ will be run to segment the ganglia based on colocalization of Hu and GFAP. 

![ganglia_seg](https://github.com/pr4deepr/GutAnalysisToolbox/blob/main/wiki_images/Cell_per_ganglia/30_Cell_per_ganglia_.png)

DeepImageJ segmentation          |  Overlay of segmentation
:-------------------------:|:-------------------------:
![](https://github.com/pr4deepr/GutAnalysisToolbox/blob/main/wiki_images/Cell_per_ganglia/31_Cell_per_ganglia_.png)  |  ![](https://github.com/pr4deepr/GutAnalysisToolbox/blob/main/wiki_images/Cell_per_ganglia/32_Cell_per_ganglia_.png)

* You can now correct the ganglia outline using the brush tool. Click on the preview below to watch this video for instructions.

<div align="left">
  <a href="https://www.youtube.com/watch?v=Zv-_tT1kzFA"><img src="https://github.com/pr4deepr/GutAnalysisToolbox/blob/main/wiki_images/Cell_per_ganglia/video_preview.png" alt="Correct ganglia outline" width="600" height="300"></a>
</div>


