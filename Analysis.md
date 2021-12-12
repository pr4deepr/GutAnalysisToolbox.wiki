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

* You can now correct the ganglia outline using the brush tool. Click on the image below to watch the instruction video.

<div align="left">
  <a href="https://www.youtube.com/watch?v=Zv-_tT1kzFA"><img src="https://github.com/pr4deepr/GutAnalysisToolbox/blob/main/wiki_images/Cell_per_ganglia/video_preview.png" alt="Correct ganglia outline" width="600" height="300"></a>
</div>


