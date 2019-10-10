For long-running simulations, the capability to restart from a checkpoint file is often important. When writing checkpoint files, LBPM will write the entire simulation state (lattice Boltzmann distributions) to disk for each MPI process, which are stored in raw binary format in the files `Restart.xxxxx`. In addition to the raw data, an LBPM also writes an input database to the file `Restart.db`, which will include user-specified parameters as well as internal parameters that are used to re-initialize the simulation.  For example, `timestep` will be automatically populated into `Restart.db` so that the simulation begins from the timestep associated with the most recent interval for checkpoint. As noted previously, this interval is set within the `Analysis` database, e.g.
```
Analysis {
       restart_interval = 50000
       // (Other settings go here...)
}
```
Within the `Color` database, setting the boolean variable `Restart = true` will result in `lbpm_color_simulator` reading the initial condition from a restart file.  If `Restart = false` the simulation will start over. When LBPM writes `Restart.db` it will automatically populate the database with `Restart = true`.  However, this will only be read into `lbpm_color_simulator` if `Restart.db` is provided as the input database, e.g.
```
mpirun -np 1 lbpm_color_simulator Restart.db
```



 