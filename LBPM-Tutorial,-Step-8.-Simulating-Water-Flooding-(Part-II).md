To simulate flow in large digital rock images it is generally necessary to run across multiple processors, ideally GPU (since the GPU are an order of magnitude faster). In this case, we will run our simulation using 8
processors with a 2 x 2 x 2 process grid. The input file is
```
Domain {
   Filename = "mask_water_flooded_water_and_oil.raw.morphdrain.raw"  
   ReadType = "8bit"  // data type
   nproc = 2, 2, 2     // process grid
   n = 300, 297, 300   // sub-domain size
   N = 600, 594, 600  // size of original image
   voxel_length = 7.0  // voxel length (in microns)
   ReadValues = -1, 0, 1, 2  // labels within the original image
   WriteValues = -1, 0, 1, 2 // associated labels to be used by LBPM
   BC = 4                // boundary condition type (0 for flux)
   Sw = 0.18
}
Color {
    tauA = 0.7;             // relaxation time for fluid A (labeled as "1")       
    tauB = 0.7;             // relaxation time for fluid B (labeled as "2") 
    rhoA   = 1.0;           // density for fluid A (in lattice units)
    rhoB   = 1.0;           // density for fluid B (in lattice units)
    alpha = 1e-3;           // controls the surface tension
    beta  = 0.95;           // controls the interface width 
    F = 0, 0, 0             // controls the external force
    Restart = false         // initialize simulation from restart file?
    timestepMax = 1000000    // maximum number of timesteps to perform before exit
    ComponentLabels = 0, -1     // number of immobile component labels in the input image
    ComponentAffinity = -1.0, -0.9  // wetting condition for each immobile component
    flux = -10.0               // volumetric flux at the z-inlet in voxels per timestep
}
Analysis {
    analysis_interval = 1000         // Frequency to perform analysis
    visualization_interval = 100000  // Frequency to write visualization data
    restart_interval = 1000000       // Frequency to write restart data
    restart_file = "Restart"         // Filename to use for restart file (will append rank)
    N_threads    = 4                 // Number of threads to use for analysis
    load_balance = "independent"     // Load balance method to use: "none", "default", "independent"
}
Visualization {
}
```
Once the simulation is launched, it is usually a good idea to check the contents of `timelog.csv` to see that the simulation is behaving in the way you expect. Note that if the code becomes unstable and produces `NaN` the simulation will automatically throw an exception and exit. This usually happens for one of the following reasons:
* the interfacial tension (as controlled by `alpha`) is too large
* the pressure drop and/or external force is too large (e.g. can be controlled by `F` or `flux`)
* the density ratio is too large (determined from densities `rhoA` and `rhoB`)
* the viscosity ratio is too large (determined from the relaxation times `tauA` and `tauB`)
* the input labels specified in `ReadValues` `WriteValues` and/or `ComponentLabels` do not match the provided image

To see the contents of the file from the linux command line, the `head` and `tail` commands are useful. The header shows the list of measures 
```
sw krw krn qw qn pw pn
0.12336 0.0033863 0.016429 -0.00013181 -0.00063952 0.33119 0.33386
0.11884 0.0038021 0.021659 -0.00014818 -0.00084415 0.33068 0.33387
0.11584 0.0043138 0.025425 -0.00016831 -0.00099196 0.33043 0.33383
```

these correspond to
* `sw` saturation of the water 
* `krw` effective permeability of the water
* `krn` effective permeability of the oil
* `qw` water flux
* `qn` oil flux
* `pw` water pressure (volume average)
* `pn` oil pressure (volume average)

Use the `tail` command see the most recent values from the simulator.
To check the simulation results in more detail, it is possible to plot the values as soon as `lbpm_color_simulator` begins to populate `timelog.csv`. Within python, code to load the time history is as follows
```
import pandas as pd
import numpy as np
from matplotlib import pyplot
D=pd.read_csv("timelog.csv",sep=" ")
pyplot.figure()
pyplot.plot(D['sw'])
pyplot.xlabel('time')
pyplot.ylabel('water saturation')
pyplot.show()
```
Slight modifications to this code can be used to print out other measures. 

[Proceed to next step in tutorial](https://github.com/OPM/LBPM/wiki/LBPM-Tutorial,-Step-9.-Restarting-Simulations)