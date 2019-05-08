If the digital rock image that you would like to use is not stored in an `8bit` or `16bit` binary file. It is fairly easy to use python to convert data to this format. Python has a number of useful image processing modules such as the Python Image Processing library ([PIL](https://pillow.readthedocs.io/en/stable/)) and Scikit-image ([skimage](https://scikit-image.org/)). These packages are freely available and able to read most commonly occurring image formats. Here we will consider how to use `skimage` to read a stack of segmented 2D tiff images and create a 3D volume. 


An example of how to read `.tif` files is available within LBPM from the directory `examples/Tiff/TiffPreprocessor.py`. Required python modules are `skimage` (which reads the input data in `.tif` format), `glob` (which finds all of the `.tif` files within a directory) and `numpy` which is used to store the data within python. The steps are as follows:
1.The required python modules are loaded into the environment
```
from skimage import io
import glob
import numpy as np
```
2. A sorted list of `.tif` images is generated and stored in `IMAGES`
```
IMAGES=sorted(glob.glob("*.tif"))
```
3. Data structures are created to store the images 
```
data=np.array([])
mydata=[]
```
4. All images are read into `mydata`
```
for im in IMAGES:
    print(im)
    image=io.imread(im)
    mydata.append(image)
```
5. The data is converted to a numpy array and written to a raw binary file called `data.raw`, which can be read directly by LBPM
```
data=np.array(mydata)
data.tofile("data.raw")
```

This approach can be easily customized. 

