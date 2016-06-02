# To install from source

Most of the Rivulet Toolbox is written in Matlab. Some of the key components were adapted from C mex files. 

To install from source files:
It requires a full installation of Matlab with the support of the image processing toolbox, the machine learning toolbox and the bioinformatics toolbox.

1. `git clone https://github.com/lsqshr/Rivulet-Neuron-Tracing-Toolbox.git`
1. Navigate to the root directory of the Rivulet folder in Matlab
1. In matlab console, run `mexall`. Then all the mex files should have been compiled
1. Double click `./Rivulet.prj` in Matlab source tree. In `Files included through analysis`, click `Refresh dependencies`. Then click the `Package` button.
1. Double click the generated `Rivulet.mlappinstall` file. Select 'install'.


# To install from precompiled package

1. Download the correct package that matches your platform at [mlappinstall]()
1. Navigate to the downloaded `*.mlappinstall` in Matlab and double click it.

If everything goes well, you can expect to see Rivulet in your installed Matlab apps. If you cannot see it, it would be very kind of your to let us know by submitting an [issue] (https://github.com/lsqshr/Rivulet-Neuron-Tracing-Toolbox/issues) or make a pull request. Let's make it a flexible tool accessible for all researchers.
