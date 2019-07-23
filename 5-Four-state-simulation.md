The interface of the **`4-state simulation`** GUI looks like this:

![](4-sim/4-sim-interface.png)

The GUI is pretty self-explanatory. It shows the model, model assumptions, and example input parameters. You can change the default parameters as you want or try them immediately by clicking the **`Simulate!`** button. Below are example output using the example input parameters:  

![](4-sim/A10-NmrLine.png)

## Notes for the input fields and options

Please see the **`Tutorial: 2-state simulation`** for general options and usage of the simulation GUIs.

The `4-state` model contains 4 ligand binding steps (A1, B2, B1, and A2) and 4 NMR observable species (P, PL, LP, and LPL). See the model shown above. It can be thought of in the following way: 

+ The free molecule P has two binding sites, `A` and `B`.
+ Site A can bind a ligand L first (step A1) to form the intermediate PL species and then site B binds another L (step B2) to form the final LPL species.
+ Alternatively, site B can bind a ligand L first (step B1) to form the intermediate LP species and then site A binds another L (step A2) to form the final LPL species.
+ Each of the four binding steps is described by an equilibrium dissociation constant `K_D` and the kinetic off rate `k_off`.
+ Due to the principle of thermodynamic cycles, only three of the four equilibrium dissociation constants are needed and the fourth can be calculated based on the first three.
+ If the two binding sites are independant, i.e. no cooperativity, steps A1 and A2 should have same K_D and k_off values. So are steps B1 and B2.
+ In addition, the two binding sites can have similar or different binding affinities and kinetic off rates, depending on how similar the two sites are.

With the 4-state model, a resonance can have 4 states corresponding to the 4 NMR observable species (P, PL, LP and LPL). Each state can have different or similar frequencies (w0_P,  w0_PL, w0_LP, and w0_LPL) and line widths (dw_P,  dw_PL, dw_LP, and dw_LPL). 

To simulate the NMR lineshape of a resonance, both the thermodynamic/kinetic parameters (three K_D values and four k_off values) and the resonance-specific parameters (w0_\* and dw_\*) are needed.

## More examples

For more examples, please refer to our publication:

> C Feng, EL Kovrigin and CB Post (2019). NmrLineGuru: Standalone and User-Friendly GUIs for Fast 1D NMR Lineshape Simulation and Analysis of Multi-State Equilibrium Binding Models. Submitted to Scientific Reports.
