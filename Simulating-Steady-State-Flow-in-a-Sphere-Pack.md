A basic example for two-fluid flow in porous media is provided in the `example/Sph1896` directory, which includes:

1. A random close packing of 1896 equally-sized spheres `pack.out`, which lists the sphere centroids and radii
2. An example input file `input.db`
3. An example bash script to run the simulation using 8 MPI processes `Simulation.sh`

Among the executables built by LBPM is `GenerateSphereTest`, which will ingest the list of spheres provided in `pack.out`, create a digitized representation of the media based on the contents of the input database `input.db`, and initialize the porespace with 50 % non-wetting fluid based on the morphological opening operation. 

# Generating Input Files for Simulation

The `lbpm_color_simulator` application requires two types of input:

1. The input file `input.db` containing the simulation parameters
2. 8-bit binary files `ID.xxxxx` that define the phase positions assigned to each MPI process

The structure of `input.db` is designed to associate particular simulation parameters with specific aspects of the formulation. Specific models are associated with their own structure within the database. However, it is useful for common elements shared between different LBM models to specified within one structure. The flow domain (i.e. a particular digital rock image) and parallel domain decomposition represent common aspects between different approaches. Information about how to interpret and partition the domain is provided within a dedicated structure
```
Domain {
    Filename = "SomeFile.raw"  // name of 8-bit binary file 
    nproc = 2, 2, 2            // Number of processors (Npx,Npy,Npz)
    n = 200, 200, 200          // Size of local domain (Nx,Ny,Nz)
    N = 400, 400, 400          // size of the input image
    nspheres = 1896            // Number of spheres
    L = 1, 1, 1                // Length of domain (x,y,z)
    BC = 0                     // Boundary condition type
    ReadValues = 255, 0, 1    // labels in Filename 
    WriteValues = 0, 1, 2     // corresponding output labels 
}
```
Some of the options provided for the domain will not be used by `GenerateSphereTest`.
For example, `Filename`, `ReadValues` and `WriteValues` have no effect on the outcome of this particular example.  However, these parameters are essential when using real digital rock images.  

In this case, the example will run on 8 MPI processes.  A 2 x 2 x 2 process grid is specified as follows
```
    nproc = 2, 2, 2            // Number of processors (Npx,Npy,Npz)
```
Based on the next line, each MPI process will be assigned a 200 x 200 x 200 sub-region 
```
    n = 200, 200, 200          // Size of local domain (Nx,Ny,Nz)
```
This means that the total simulation domain is 400 x 400 x 400. For the sphere packing, the domain size can be modified by changing these values, which will either increase or decrease the resolution of the simulation or distribute the domain across a larger number of MPI processes. This flexibility is useful for performance benchmarking or testing LBPM. The number of spheres matches what is provided in `pack.out`
```
    nspheres = 1896            // Number of spheres
```
Generating input for the two-fluid simulation is accomplished as follows
```
mpirun -np 8 $LBPM_DIR/GenerateSphereTest input.db
```
Successful completion of the example should provide output similar to the following
```
********************************************************
Running Sphere Packing pre-processor for LBPM-WIA	
********************************************************\
Reading the sphere packing 
Reading the packing file...
Number of spheres extracted is: 1896
Domain set.
Sauter Mean Diameter (computed from sphere packing) = 42.689362 
Media porosity = 0.359964 
MorphOpen: Initializing with saturation 0.500000 
Media Porosity: 0.370906 
Maximum pore size: 17.721579 
Performing morphological opening with target saturation 0.500000 
Final saturation=0.486349
Final critical radius=6.035290
```
If you type `ls -l`, you should see a set of eight binary files, which provide the input for the 8 MPI processes assigned above. 
```
-rw-rw-r--. 1 mcclurej mcclurej 8242408 Sep  6 15:17 ID.00000
-rw-rw-r--. 1 mcclurej mcclurej 8242408 Sep  6 15:17 ID.00001
-rw-rw-r--. 1 mcclurej mcclurej 8242408 Sep  6 15:17 ID.00002
-rw-rw-r--. 1 mcclurej mcclurej 8242408 Sep  6 15:17 ID.00003
-rw-rw-r--. 1 mcclurej mcclurej 8242408 Sep  6 15:17 ID.00004
-rw-rw-r--. 1 mcclurej mcclurej 8242408 Sep  6 15:17 ID.00005
-rw-rw-r--. 1 mcclurej mcclurej 8242408 Sep  6 15:17 ID.00006
-rw-rw-r--. 1 mcclurej mcclurej 8242408 Sep  6 15:17 ID.00007
```
In these files, voxels inside of the spheres are labeled as 0, non-wetting phase is labeled as 1, and wetting phase is labeled as 2. The values 1 and 2 are always interpreted by `lbpm_color_simulator` as non-wetting and wetting phase, respectively. Solid labels should be non-positive, meaning that a signed 8-bit integer should be used when assigning multiple solid mineral values. This is beyond the scope of the present example.

# Running Two-fluid Flow Simulation

Once the input files have been generated based on the desired domain decomposition, 
two-fluid flow simulation can performed.
Parameters for the color model are specified in `input.db` as follows  
```
Color { 
  tauA   = 0.7;     // relaxation time for fluid A
  tauB   = 0.7;     // relaxation time for fluid B  
  rhoA   = 1.0;     // mass density for fluid A  
  rhoB   = 1.0;     // mass density for fluid B
  alpha = 1e-3;     // controls interfacial tension between fluids
  beta  = 0.95;     // controls interface width
  F = 0, 0, 1.0e-5  // external body force applied to the system
  Restart = false   // restart from checkpoint file?
  din = 1.0         // density at inlet (if external BC is applied)
  dout = 1.0                 // density at outlet (if external BC is applied )  
  timestepMax = 3000         // maximum number of timesteps to simulate  
  flux = 0.0                 // volumetric flux in voxels per timestep 
  ComponentLabels = 0        // list of solid mineral labels 
  ComponentAffinity = -1.0   // list of mineral affinities 
}  
```
If another flow model is used (for example, an MRT single fluid flow model) the input values for the the Color model will be ignored. To run the color model on 8 MPI processes, 
```
mpirun -np 8 $LBPM_DIR/lbpm_color_simulator input.db
```
When the simulation starts running, you should see output similar to the following
```
********************************************************
Running Color LBM	
********************************************************
Read input media... 
Initialize from segmented data: solid=0, NWP=1, WP=2 
Media porosity = 0.359964 
Initialized solid phase -- Converting to Signed Distance function 
Domain set.
Create ScaLBL_Communicator 
Set up memory efficient layout, 2961641 | 2961664 | 8242408 
Allocating distributions 
Setting up device map and neighbor list 
Components labels: 1 
   label=0, affinity=-1.000000
Initializing distributions 
Initializing phase field 
********************************************************
No. of timesteps: 3000 
Affinities - rank 0:
Main: 0
Thread 1: 1
Thread 2: 2
Thread 3: 3
```
This indicates that the simulation is running. Pay attention to the fact that the porosity should match what you expect. An excellent practice is to periodically inspect the `timelog.tcat` file to make certain that your simulation is running properly. The `timelog.tcat` file is a space-delimited CSV file that contains a time history of averages extracted from the simulation _in situ_, which are most typically computed every 1000 timesteps. To quickly check the simulation values while a simulation is running, it is often useful to use a command such as
```
 cat timelog.tcat | awk '{print $1,$3,$4,$5,$18,$21}'
```
this will print columns 1, 3, 4, 5, 18 and 21, which correspond to the `timestep`, wetting fluid saturation `sw`, wetting fluid pressure `pw`,  non-wetting fluid pressure `pw`,
wetting fluid velocity in the z-direction `vawz`,  and non-wetting fluid velocity
in the z-direction `vanz`. A red flag would be if any of these values become `nan`,
in which case you should re-evaluate the parameters specified for the Color model 
in `input.db`. The most common reason to obtain `nan` values is when the interfacial tension 
or body force is too large, if the relaxation times are chosen outside of the stable range, or if the density ratio is too large.




