Simulation of single phase flow can be performed using a multi-relaxation time (MRT) implementation of the lattice Boltzmann method. Based on the multi-scale Chapman-Enskog expansion, the MRT approach can be shown to recover the Navier-Stokes equations, and has been applied widely to measure permeability and also to study non-Darcian flows.

To run the MRT approach, the input database should be populated with an `MRT` category that specifies the associated parameters. If parameters are not specified, LBPM will automatically assign default parameters. 
A basic validation case of Poiseuille flow between parallel plates is included as a unit test within LBPM. Units tests are contained within the project sub-directory `$LBPM_DIR/tests`. 

An example input file to run the Poiseuille validation is as follows
```
MRT {
    tau  = 1.0          // relaxation time (controls viscosity)
    F = 0, 0, 1.0e-4    // external body force
    timestepMax = 2000  // maximum number of timesteps
}
Domain {
    nproc = 1, 1, 1     // Number of processors (Npx,Npy,Npz)
    n = 16, 16, 16      // Size of local domain (Nx,Ny,Nz)
    BC = 0
}
```
To launch the test, execute the command
```
mpirun -np 1  $LBPM_DIR/tests/TestPoiseuille poiseuille.db
```
output for the unit test is as follows:
```
********************************************************
Running Unit Test: TestPoiseuille	
********************************************************
voxel length = 1.000000 micron 
voxel length = 1.000000 micron 
Create ScaLBL_Communicator 
Set up memory efficient layout 
Allocating distributions 
Setting up device map and neighbor list 
Initializing distributions 
Beginning AA timesteps...
********************************************************
     -nan
     -nan
-------------------------------------------------------------------
********************************************************
CPU time = 0.000654 
Lattice update rate (per core)= 5.500894 MLUPS 
Lattice update rate (total)= 5.500894 MLUPS 
********************************************************
Force: 0.000000,0.000000,0.000100 
Channel width=14.000000 
ID flag vz       analytical
0  b    0.000000 0.000000
0  b    0.000000 0.000000
1  a    0.002075 0.002025
1  a    0.005675 0.005625
1  a    0.008675 0.008625
1  a    0.011075 0.011025
1  a    0.012875 0.012825
1  a    0.014075 0.014025
1  a    0.014675 0.014625
1  a    0.014675 0.014625
1  a    0.014075 0.014025
1  a    0.012875 0.012825
1  a    0.011075 0.011025
1  a    0.008675 0.008625
1  a    0.005675 0.005625
1  a    0.002075 0.002025
0  b    0.000000 0.000000
0  b    0.000000 0.000000
```
The final lines produce a direct comparison between the simulated velocity field and the analytical solution. A reasonably accurate solution is obtained for a channel width of 14 voxels. Increasing the resolution will produce more accurate solutions.

[Proceed to next step in tutorial](https://github.com/OPM/LBPM/wiki/LBPM-Tutorial,-Step-4.-Permeability-Measurement)
