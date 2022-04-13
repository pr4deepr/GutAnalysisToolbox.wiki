
Every effort has been made to make sure the installation and configuration works across devices (Mac and Windows OS), however, there will always be some unforeseen bugs. 

Make sure you follow the [installation and configuration](https://github.com/pr4deepr/GutAnalysisToolbox/wiki#installation-and-configuration) first.

Tips: 

Please try the analysis on the sample images provided [here](https://github.com/pr4deepr/GutAnalysisToolbox/tree/main/Sample%20Images) to ensure you have installed GAT properly. 


***

## Common issues we've come across


### Tensorflow errors

If the images are not being segmented and you get the following or a similar output in the `Console`:

> [WARNING] The JVM seems to have crashed when loading the TensorFlow JAR library: file:/Applications/Fiji.app/jars/libtensorflow-1.15.0.jar

> [WARNING] Please run Edit > Options > TensorFlow and choose another version or delete the crash file to load the JAR library again.

> [ERROR] Could not load TensorFlow. Check previous errors and warnings for details.

> [WARNING] CSBDeep canceled.

you may need to change the Tensorflow version on your Fiji installation. 

Follow the instructions at the [CSBDeep website](https://github.com/CSBDeep/CSBDeep_website/wiki/CSBDeep-in-Fiji-%E2%80%93-Installation#install-tensorflow-gpu-native-libraries) and try a different Tensorflow version. Make sure it has CPU on the name. 

To use Tensorflow GPU you need an NVIDIA graphics card and need to install [CUDA 10.1](https://developer.nvidia.com/cuda-toolkit-archive) and `[cuDNN>=7.5.1](https://developer.nvidia.com/rdp/cudnn-archive)`. 

### Apple Mac: M1 processor tensorflow problem
 
There is a known issue using GAT on Mac OS with Apple M1 chips. There are tensorflow compatbility issues when running GAT models in Fiji StarDist. Unfortunately, we do not have a fix for this. It works fine on a Mac OS with Intel chips as far as we know.

*************

### Out of memory errors

When running StarDist on really large images or if your computer has low RAM, it is possible that you may run out of memory. You can check your Task Manager in Windows or [Activity monitor](https://support.apple.com/en-au/guide/activity-monitor/actmntr1004/mac) in Mac. 

For example, you may get an error printed on your console window:

![memory error StarDist](https://github.com/pr4deepr/GutAnalysisToolbox/blob/main/wiki_images/errors/memory_error_stardist.png)

Specifically you may see: `java.util.concurrent.ExecutionException: java.lang.OutOfMemoryError: Java heap space`

This means you ran out of memory. If you keep getting this error and if GAT says no cells found even though there are, then you may have to either:

* use a computer with more RAM (32 GB or higher, depends on image size)
* use [QuPath for analysis](https://github.com/pr4deepr/GutAnalysisToolbox/wiki/4.-QuPath-for-analysing-ENS) as it is more memory efficient. You could export the ROIs and use it within FIJI as well.


### CLIJ errors

CLIJ is a powerful and user-friendly GPU-accelerated image processing library. GAT uses CLIJ under the hood to speed up things and future development will use GAT extensively. If you get errors related to CLIJ, please have a look at this [webpage](https://clij.github.io/clij-docs/troubleshooting).
Make sure you update your GPU drivers as well.

************
## Installation issue: 

### Cannot find GAT update site

In case you cannot find the Gut Analysis Toolbox update site, you can enter it manually. Click on “Add update site”

![install_gat_update_site](https://github.com/pr4deepr/GutAnalysisToolbox/blob/main/wiki_images/5_add_update_site.png)

* A new row will appear with empty boxes under URL column. 

![install_gat_update_site](https://github.com/pr4deepr/GutAnalysisToolbox/blob/main/wiki_images/6_add_update_site.png)

* Enter the following URL in the box: https://sites.imagej.net/GutAnalysisToolbox/

![install_gat_update_site](https://github.com/pr4deepr/GutAnalysisToolbox/blob/main/wiki_images/7_add_update_site.png)
  
* Double click on “New” which is under the “Name” column and enter “GAT”.

![install_gat_update_site](https://github.com/pr4deepr/GutAnalysisToolbox/blob/main/wiki_images/8_add_update_site.png)

### Model files installation error

In the newest version of GAT, the model files will be downloaded and installed automatically from the update site. If you have an older version and GAT cannot find model files for segmentation, you may have to try the following. 

Please update ImageJ by going to `Help` -> `Update ImageJ`. Once updated, restart Fiji. If you already installed GAT, untick GAT update site and try the GAT installation process again. 

* The models for neuron and ganglia segmentation are within `Fiji.app/models` folder. They contains models for:
  - Enteric neuron model: 2D_enteric_neuron_v4_1.zip
  - Enteric neuron subtype model: 2D_enteric_neuron_subtype_v4_1.zip
  - Ganglia model: 2D_enteric_ganglia_v2.bioimage.io.model

The download may take a while as the model files are large.


## Support

If you have any difficulties which are not resolved above, suggestions, or find any bugs, you can use any of the following means of getting in touch:

* Use [this link](https://forms.gle/oEpFMtQo29Dr9AQT7) to access a Google form for submitting issues or questions.

OR

* Create a post under [Issues](https://github.com/pr4deepr/GutAnalysisToolbox/issues) 

OR

* Post the problem on the [Imagesc forum](https://forum.image.sc/) and tag @pr4deepr
