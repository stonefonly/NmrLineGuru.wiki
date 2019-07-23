The interface of the **`2-state simulation`** GUI looks like this:

![](2-sim/2-sim-interface.png)

The GUI is pretty self-explanatory. It shows the model, model assumptions, and example input parameters. You can change the default parameters as you want or try them immediately by clicking the **`Simulate!`** button. Below are example output using the example input parameters:  

![](2-sim/A10-NmrLine-50pts.png)

## Notes for the input fields and options

**Experimental conditions**: the total P or total L concentrations could be a single number (e.g. `300 uM` as shown for total P) if same for all titration points, or a full list (e.g. `0 100 200 300 600 900` as shown for total L) if different for all titration points. 

**Binding parameters** are the thermodynamic and kinetic constants for describing the binding system. We use equilibrium dissociation constant `K_D` and the kinetic off rate `k_off`. The on rate k_on will be automatically calculated. 

**Resonance parameters of each species** are specific for the resonance you want to simulate. They are all in `angular frequency` (i.e. rad/s, not Hertz; 1 Hertz = 2*Pi rad/s) to be consistent with the off-rate unit. Example input values are for a resonance named `A10` with native chemcial shift at `0 rad/s` for the unbound (free) `P` species and `500 rad/s` for the bound `PL` species; the line width is `100 rad/s` for both species. 

**Standard Deviation of Noise** at the level of 0.1 gives signal/noise (s/n) level about 50. Modern NMR spectra usually have s/n > 100. We used this low s/n to demonstrate the robustness of the fitting GUIs. Please change it to any value you prefer.

**Range of X axis (rad/s)** should be covering the range of your interest, or at least larger than the range containing the observable NMR species (e.g. -200-700 rad/s to cover the range containing P at 0 and PL at 500 as shown in our example).

**Offset% between lines** determines how the simulated lineshape data are plotted along y axis in the output plot. It could be any value >= 0. For 0, the output lineshape data will be plotted in an overlapping way in the same y range; For a value >=100, they are totally separated along y and plotted from the bottom to top (as shown above); For a value between 0 and 100, they are partially overlapping along y axis. Below is example output with Offset% = 0 (other parameters are default values).

![](2-sim/A10-NmrLine-overlap.png)

**#points on each line** determines the number of data points to sample each simulated ideal lineshape line with the specified noise. The sampled data points will be equally spaced along x axis, plotted as dots in the output figure, and saved in text format for future use (e.g fitting; see `output parameters` below).

**Display the simulated ideal lines only**: if selected, this option will hide the sampled data points in the output figure and plot only the ideal lineshape data as smooth lines. Example output with this option selected is shown below (other parameters are default values).

![](2-sim/A10-NmrLine-ideal.png)

**Generate the simulated concentration changes of each species**: if selected, this option will generate and plot the concentration change of each species during the titration process. Below is an example of the extra plot generated with this option selected (other parameters are default values).

![](2-sim/A10-Species.png)

**Output parameters**:

+ The simulated output figures can be saved in different selected formats (.PNG, .EPS, and .FIG) in the specified folder. 
+ The sampled lineshape data points with noise can also be saved in .TXT format for future analysis (e.g fitting) if the `TXT` box is ticked.
+ If concentration change of each species is simulated, the data will also be saved in the same folder and same chosen formats as the simulated lineshape data.

## More examples

For more examples, please refer to our publication:

> C Feng, EL Kovrigin and CB Post (2019). NmrLineGuru: Standalone and User-Friendly GUIs for Fast 1D NMR Lineshape Simulation and Analysis of Multi-State Equilibrium Binding Models. Submitted to Scientific Reports.
