For performance testing purposes it can be useful to be able to quickly generate synthetic test cases to assess the performance of LBPM, without needing to rely on large image sizes to construct subdomains. A  simple case can be constructed by using a random close pack of 1896 spheres, which is available from the `example/Sph1896` directory. To set up a simulation from the example, copy the contents of the example directory to some working location, e.g.
`cp -r $LBPM_DIR/example/Sph1896 ./`
An example input file `input.db` is included. The `GenerateSphereTest` executable will convert the provided sphere packing into a binary format, discretizing the sphere system into a single `400x400x400` sub-domain.  To generate the input data, run the command
```
[mcclurej@thor Sph1896]$ mpirun -np 1 $LBPM_DIR/bin/GenerateSphereTest input.db
********************************************************
Running Sphere Packing pre-processor for LBPM-WIA	
********************************************************
voxel length = 0.002500 micron 
Reading the sphere packing 
Reading the packing file...
Number of spheres extracted is: 1896
Domain set.
Sauter Mean Diameter (computed from sphere packing) = 42.689362 
Media porosity = 0.359964 
MorphOpen: Initializing with saturation 0.500000 
Media Porosity: 0.365340 
Maximum pore size: 17.721579 
Performing morphological opening with target saturation 0.500000 
Final saturation=0.491425
Final critical radius=6.035290
```
This will create a single input file `ID.00000`. The sphere pack is fully periodic, which means that it can be repeated arbitrarily many times in any direction and each process should perform identical computations. If we want to run this example with a process grid that is `4x4x4`, we can create `64` copies of this input file as follows
```
```