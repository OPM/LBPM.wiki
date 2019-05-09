It is often useful to generate initial conditions for a 2-phase flow simulation based on a morphological approach. In particular, morphological tools can be used to provide a physical reasonable initial condition in cases where direct experimental observations are not available. These initial configurations are compatible with any of the 2-phase simulation protocols used by `lbpm_color_simulator`. Effectively all these initialization approaches achieve is alter the fluid labels within the input files used by each local sub-domain, `ID.xxxxx`. 

**Note: when `Restart = true` fluid labels assigned from `ID.xxxxx` will not be used by `lbpm_color_simulator`**

There are currently three morphological pre-processors in LBPM
* `lbpm_morphdrain_pp` -- initialize fluid configuration based on morphological drainage
* `lbpm_morphopen_pp` -- initialize fluid configuration based on morphological opening
* `lbpm_morph_pp` -- initialize fluid configuration based on morphological opening applied to the largest connected component

In this part of the tutorial we are focused on `lbpm_morphdrain_pp` because it is the least controversial. Although it is not perfect, the morphological drainage operation does a good job of approximating configurations observed along primary drainage processes performed under water-wet conditions. A limitation is that fluid trapped in the corners will not stop the morphological operation from eroding it. This should not discourage you too much -- morphological tools are very practical and can save you a lot of time! It is also a good thing to be skeptical.

Since the morphological operation works on the input domain, associated parameters are added to the `Domain` section of the input file. Here we will set a target saturation `Sw = 0.20`, which will run the morphological drainage operation until the fluid labeled as `2` in `ID.xxxxx` occupies 20% of the pore space or less.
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
   BC = 0
   Sw =	0.20
}
```

