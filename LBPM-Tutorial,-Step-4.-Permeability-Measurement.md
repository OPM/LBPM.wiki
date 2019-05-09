It is straightforward to apply the MRT LBM to measure permeability from a digital rock image. As in the previous example, we populate the input file to provide the parameters needed by the MRT model
```
MRT {
   tau = 1.0
   F = 0.0, 0.0, 1.0e-5
   timestepMax = 20000
   tolerance = 0.01
}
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
}
```
here we have added `tolerance`, which is simply a steady-state termination criterion. The absolute relative deviation in the total flow rate is computed at an interval of `1000` timesteps. If the deviation drops below `tolerance` the simulation will exit. 

To launch the permeability simulation with the desired number of MPI processes, we use `lbpm_permeability_simulator`. Since we have defined the process grid based on `nproc = 2, 2, 2`, we must use 8 MPI processes. 
```
mpirun -np 8 lbpm_permeability_simulator input.db
```
Successful 

[Proceed to next step in tutorial](https://github.com/OPM/LBPM/wiki/LBPM-Tutorial,-Step-5.-Assessing-Steady-State-Permeability)