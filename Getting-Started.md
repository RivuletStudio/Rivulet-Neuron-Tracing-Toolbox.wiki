# Installation
## To install from source

Most of the Rivulet Toolbox is written in Matlab. Some of the key components were adapted from C mex files. 

To install from source files:
It requires a full installation of Matlab with the support of the image processing toolbox, the machine learning toolbox and the bioinformatics toolbox.

1. `git clone https://github.com/lsqshr/Rivulet-Neuron-Tracing-Toolbox.git`
1. Navigate to the root directory of the Rivulet folder in Matlab
![](https://dl.dropboxusercontent.com/u/62844974/RivuletWIKI/cd.png)
1. In matlab console, run `mexall`. Then all the mex files should have been compiled
![](https://dl.dropboxusercontent.com/u/62844974/RivuletWIKI/mex.png)
1. In matlab console, cd `../../../` to get back to the project root
1. In matlab console, run `open Rivulet.prj`. 
![](https://dl.dropboxusercontent.com/u/62844974/RivuletWIKI/openprj.png)
1. In the `Files included through analysis` panel, click the button `Refresh dependencies`. Then click the `Package` button.
![](https://dl.dropboxusercontent.com/u/62844974/RivuletWIKI/package1.png)
![](https://dl.dropboxusercontent.com/u/62844974/RivuletWIKI/package2.png)
1. Double click the generated `Rivulet.mlappinstall` file. Select 'install'.
![](https://dl.dropboxusercontent.com/u/62844974/RivuletWIKI/findinstall.png)
![](https://dl.dropboxusercontent.com/u/62844974/RivuletWIKI/installwindow.png)

Now you see it here:
![](https://dl.dropboxusercontent.com/u/62844974/RivuletWIKI/app.png)
![](https://dl.dropboxusercontent.com/u/62844974/RivuletWIKI/final.png)

## To install from precompiled package

1. Download the correct package that matches your platform at [mlappinstall]()
1. Navigate to the downloaded `*.mlappinstall` in Matlab and double click it.

If everything goes well, you can expect to see Rivulet in your installed Matlab apps. If you cannot see it, it would be very kind of your to let us know by submitting an [issue] (https://github.com/lsqshr/Rivulet-Neuron-Tracing-Toolbox/issues) or make a pull request. Let's make it a flexible tool accessible for all researchers.

# Standard Usage Pipeline
## Load data into Rivulet toolbox (I/O)
You can either load files or load variables from your Matlab workspace into Rivulet toolbox. Rivulet supports directly loading Vaa3D-Raw (*.v3draw; requires Vaa3D Matlab IO toolbox in your matlab path), 3D TIFF (*.tif) and 3D Nifti (*.nii). 

To load data from file, click `Load Image`; To load *.swc, click `Load SWC`.

To load data from Matlab workspace, click `Reload Workspace`, then select an entry from the top right variable list. All 3D matrices are treated as the input images (the domain of voxel values do not matter); 2d matrix with 7 columns are treated as swc; other 2d matrices are treated as 2d image for showing. When your work is done, you can click the button 'All to workspace' to save the input image, binarised image, soma volume and the reconstructed swc to your workspace.   

## Image Filtering (Optional)
Click 'Filter' to enhance the image with Hessian based filtering. Sigma is the maximum sigma value for the Gaussian fitler. Larger values would enable better results but more memory consuming.

## Image Threshold Segmentation
Tune the background threshold a bit with the sliding bar and click `Update`

## Soma Detection (Optional)
If the soma detection is expected for your tracing (`soma` is ticked in in your tracing panel), click 'Craw' in 'Soma detection' panel. Then the detected soma center will be used as the source point for backtracking instead of the point with the maximum distance transform. The soma surface will be used to enhance the tracing results around the soma region.

## Tracing
Click 'Trace' in 'Tracing Parameters' panel to start tracing (check 'soma' if you would like to use the detected soma location and surface to enhance the tracing results). The * highlighted parameters might need to be tuned a bit to achieve the ideal results.