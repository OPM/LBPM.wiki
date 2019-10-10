Control over visualization options is set within the `Visualization` section of the input file
```
Visualization {
    write_silo = true     // write SILO databases with assigned variables
    save_8bit_raw = true  // write labeled 8-bit binary files with phase assignments
    save_phase_field = true  // save phase field within SILO database
    save_pressure = false    // save pressure field within SILO database
    save_velocity = false    // save velocity field within SILO database
}
```
LBPM provides two main options for visualization. The first is the writing of 8-bit raw binary files, which are labeled based on the timestep.  For example, if `visualization_interval = 10000` (specified within the `Analysis` section of the input file) the first 8-bit binary file will be written when `timestep = 1000` and will be named `id_t1000.raw`. Additional files will be written subsequently at the specified interval. Similarly, higher fidelity visualization files are written using the SILO format, which are stored within the directories `vis1000`. The summary file `LBM.visit` enumerates these files so that they can be loaded directly into VisIt or other visualization software. By default, only the phase field will be saved. Visualization for other variables, such as the pressure and velocity fields, can be enabled by setting the associated flags to `true`.

