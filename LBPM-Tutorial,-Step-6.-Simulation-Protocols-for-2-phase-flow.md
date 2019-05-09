In this step of the LBPM tutorial we provide an overview of the approach to simulate two-fluid flow using a color lattice Boltzmann model. An overview of the color model implemented within LBPM is available from [McClure et al.](https://www.sciencedirect.com/science/article/pii/S0010465514000927). Note that while the model formulation is the same, the implementation details used within LBPM have changed considerably since the time of publication. This is due to more recent performance optimizations, particularly to achieve the highest possible performance based on the evolution of GPU architectures and the vastly diminished relative performance for CPU cores.

To set parameters for a two-phase flow with the color model, we add a `Color` section to `input.db`. 
```
Color {
}
```

[Proceed to next step in tutorial](https://github.com/OPM/LBPM/wiki/LBPM-Tutorial,-Step-7.--Morphological--Initial-Conditions-for-2-phase-Flow)