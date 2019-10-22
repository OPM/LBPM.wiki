LBPM morphological pre-processing tools include functionality to re-label portions of the solid that are in contact with oil (i.e. the fluid labeled `1`). These assignments are made based on a mapping between the `ComponentLabels` and `HistoryLabels` fields within the `Domain` database structure. Each field is a comma-separated list of values such that a matching number of entries is provided for each of the two fields. For example, if the image contains solid component labels `0, -1, -2`, the input file should be modified to specify what history label should be assigned for each component, e.g.
```
Domain {
   Filename = "mask_water_flooded_water_and_oil.raw"  
   ReadType = "16bit"  // data type
   N = 601, 594, 1311  // size of original image
   nproc = 2, 2, 2     // process grid
   n = 300, 297, 300   // sub-domain size
   voxel_length = 7.0  // voxel length (in microns)
   ReadValues = 0, 1, 2  // labels within the original image
   WriteValues = 0, 2, 1 // associated labels to be used by LBPM
   InletLayers = 0, 0, 10 // specify 10 layers along the z-inlet
   checkerSize = 10       // size of the checker to use
   BC = 0                 // boundary condition type (0 for periodic)
   ComponentLabels = 0
   HistoryLabels = -1
}
```
Labels in the input image will be assigned a new label based on the fluid history for any voxels that are within a distance of two voxels from the morphologically-assigned non-wetting fluid. When this condition is met, label `0` will be reassigned as `-1`.  The output image (e.g. `mask_water_flooded_water_and_oil.raw.morphdrain.raw`) will therefore contain two distinct solid labels, each of which may be assigned a different wettability. For the present image, only label `0` is present, so the only labels in the final image will be `0` and `-1`. If the original image contains multiple solid labels (for example, the situation where multiple minerals are present, each with a different label),
then both `ComponentLabels` and `HistoryLabels` should be vectors. Up to 128 different labels may be assigned, based on the fact that the data type `signed char` provides 255 possible values, of which 128 are non-positive. LBPM associates positive labels with mobile components.

We can check the labels in python after running `lbpm_morphdrain_pp`
```
import numpy as np
import matplotlib.pylab as plt
Nx=600
Ny=594
Nz=600
ID = np.fromfile('mask_water_flooded_water_and_oil.raw.morphdrain.raw',dtype = np.uint8)
plt.figure(1)
plt.title('morphological drainage')
plt.pcolormesh(ID[300,:,:],cmap='hot',vmax=3)
plt.grid(True)
plt.show()
```
![](https://user-images.githubusercontent.com/5078261/66949860-3c70ea80-f025-11e9-8be6-fa5f80d42527.png)

We can see that new labels are assigned based on the position of the morphologically-assigned oil (red) and
water (yellow). At the beginning of the morphological routine, all solid voxels are assigned the label `0`.
Once the final fluid configuration is established, `lbpm_morphdrain_pp` generates a signed distance map to the oil (i.e. label `1`). Any voxels that are both assigned label `0` and less than two voxels from the oil will be re-assigned the label `-1`. However, since the data is read into python as an unsigned integer (i.e. `np.unit8`) python represents the newly-assigned value `-1` as the positive number `255`. These appear as white in the image above.
[Proceed to next step in tutorial](https://github.com/OPM/LBPM/wiki/LBPM-Tutorial,-Step-8.-Simulating-Water-Flooding-(Part-I))