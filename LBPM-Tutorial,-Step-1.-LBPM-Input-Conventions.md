Digital rock data exists in many possible formats. Commonly-used conventions for storing digital rock images can differ in a number of ways

* File format (raw binary, tiff, netcdf, etc.)
* Segmented vs. Unsegmented (i.e. "grey-scale")
* Data Type (integer, floating point, etc.)
* Byte order (big endian vs. little endian)

LBPM simulation tools are able to read raw binary files listing signed integers that are `8bit` or `16bit` in length. If the image you want to use is stored in this format, the suggested approach is to rely on python modules to read input data into a numpy array and convert it to an `8bit` integer. See [this example for advice on how to import TIFF images](https://github.com/OPM/LBPM/wiki/LBPM-Tutorial,-Step-1a.-Converting-TIFF-images-(optional))

Within LBPM, information ingested from segmented images is mapped to an array of signed `8bit` integers. An `8bit` integer can be assigned possible values between `-127` and `128`, meaning that LBPM internal data structures can only distinguish a maximum of `256` labels within a given input image. In typical situations, a much smaller number of labels are needed. 

For this tutorial we will use input data from [Digital Rocks Portal](https://www.digitalrocksportal.org/projects/172/origin_data/689/), which can be downloaded directly from a web browser or by using `wget` from the linux command line
```
wget  --no-check-certificate https://www.digitalrocksportal.org/projects/172/images/115521/download/
```
If you download the file using `wget` (rather than using the website directly) you will notice that the image is saved to the file `index.html`. In this case we will rename the image
```
mv index.html mask_water_flooded_water_and_oil.raw
```
Metadata stored on Digital Rocks Portal indicates that the image type is a raw binary file containing 16-bit unsigned integer data. The data is stored as a regular array with width `Nx=601`, height `Ny=594` and the number of slices `Nz=1311`. This information tells us how to read the volumetric image into python.  

1. Load the required modules
```
import numpy as np
import matplotlib.pylab as plt
```
2. Set the image dimensions
```
Nz = 1311
Ny = 594
Nx = 601
```
3. Read the image into a numpy array, then re-shape it to match the image dimensions
```
ID = np.fromfile('mask_water_flooded_water_and_oil.raw',dtype = np.uint16)
ID.shape = (Nz,Ny,Nx)
```
4. Quickly visualize a slice of the data to verify that the image has been properly read into python
```
plt.figure(1)
plt.title('segmented image')
plt.pcolormesh(ID[300,:,:],cmap='hot')
plt.grid(True__)
plt.axis('equal')
plt.show()
```
From python you should be see that the input data matches what you expect:

![](https://user-images.githubusercontent.com/5078261/57390278-452edc00-71bc-11e9-9488-916fc733d2be.png)

Sometimes problems occur. Usually these are immediately apparent when viewing the data in python. Examples of common mistakes include:
1. Reading the image using the wrong wrong data type
2. Re-shaping the image to the wrong dimensions

At this stage, you should have established that you are able to properly ingest the data you want to use. The next step is to pre-process the data using LBPM to prepare the data for simulation.

[Proceed to Step 2](https://github.com/OPM/LBPM/wiki/LBPM-Tutorial,-Step-2.-Performing-a-domain-decomposition)  