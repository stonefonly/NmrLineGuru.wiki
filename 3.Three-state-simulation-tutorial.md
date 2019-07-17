The interface of the **`3-state simulation`** GUI looks like this:

![](3-sim/3-sim-interface.png)

The GUI is pretty self-explanatory. It shows the model, model assumptions, and example input parameters. You can change the default parameters as you want or try them immediately by clicking the **`Simulate!`** button. Below are example output using the example input parameters:  

![](3-sim/A10-NmrLine.png)

## Notes for the input fields and options

Please see the **`Tutorial: 2-state simulation`** for general options and usage of the simulation GUIs.

The `3-state` model contains a ligand binding step (A) followed by an isomerization step (B). See the model shown above. It has some unique features:

+ Equilibrium of the ligand binding step depends on ligand concentration but that of the isomerization step does not. 
+ The ligand binding step is described by an equilibrium dissociation constant `K_D` and the kinetic off rate `k_off`.
+ The isomerization step is described by an equilibrium isomerization constant `K_eq` (defined by [PL]/[P'L]) and the kinetic reverse rate `k_rev`.

With the 3-state model, a resonance can have 3 states corresponding to the 3 NMR observable species (P, PL and P'L). Each state can have different or similar frequencies (w0_P,  w0_PL, and w0_P'L) and line widths (dw_P,  dw_PL, and dw_P'L). 

To simulate the NMR lineshape of a resonance, both the thermodynamic/kinetic parameters (K_D, K_eq, k_off, and k_rev) and the resonance-specific parameters (w0_\* and dw_\*) are needed.

## More examples

For more examples, please refer to our publication:

> C Feng, EL Kovrigin and CB Post (2019). NmrLineGuru: Standalone and User-Friendly GUIs for Fast 1D NMR Lineshape Simulation and Analysis of Multi-State Equilibrium Binding Models. Submitted to Scientific Reports.
