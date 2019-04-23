The interface of the **`3-state fitting`** GUI looks like this:

![](3-fit/3-fit-interface.png)

The GUI is pretty self-explanatory. It shows the model, model assumptions, and example input parameters. You can use the default parameters or change them as you want.

## Notes for the input fields and options

Please see the **`Tutorial: 2-state fitting`** for general options and usage of the fitting GUIs.

Please see the **`Tutorial: 3-state simulation`** for the meanings of parameters in the 3-state model.

## Example input data and fitted results

The experimental lineshape data for E22A CsnN174 chitosanase binding with the chitosan hexamer substrate (GlcN)6 were used to compare the fitting quality of NmrLineGuru to two other packages, IDAP and TITAN. Data from multiple peaks were globally fitted in all three cases. See the reference paper below for more details.

![](3-fit/kovrigin-data-fittings.png)

The experimental lineshapes shown above especially W28, resemble some simulation in the reference paper with one peak shifting and deceasing intensity and another peak gradually showing up. This behavior indicates that the underlying mechanism is fast ligand binding coupled with slow isomerization (3-state model), consistent with the reported analysis. Global fitting of the selected 1D spectral slices by NmrLineGuru gives similar thermodynamic and kinetic parameters to those from IDAP and TITAN within error limits.

For the purpose of demonstration, the raw 1D lineshape data for W28 and G43 and the fitted parameters with NmrLineGuru using only these two datasets are provided in the following zipped folder:

[Click to downlad example 3-state lineshape data and fitted results](3-fit/example-3-state.zip)

The two example datasets are globally fitted with the 3-state fitting GUI in NmrLineGuru using the following settings after inspecting the raw lineshape data:

![](3-fit/kovrigin-data-settings.png)

Please note that: due to the existence of multiple states (`PL` and `P'L`) in the last line in each dataset, the line frequency/width of the `PL` and `P'L` states for each dataset cannot be automatically estimated by the fitting algorithm (the free `P` state can still be automatically estimated based on the first line). So you can specify these values (a fixed value or a search range)  by creating text files `PL.txt` and `P'L.txt` in the correspoinding dataset folder (e.g. `G43N-HN_x_w1` and `W28N-HN_x_w2` here).

For example, the `PL.txt` in `G43N-HN_x_w1` folder contains the following two lines:    
5410 5450   
15 25   

This is to tell the fitting programe to search the optimal frequency between 5410 and 5450 s<sup>-1</sup> and optimal line width between 15 and 25 s<sup>-1</sup> for the `PL` state of this `G43N-HN_x_w1` resonance. If the two values in the 1st/2nd line are the same, it's to tell the programe to fix the frequency/width at the specified value instead of searching it. Check the `PL.txt` and `P'L.txt` files in each dataset to see how they works.

The globally fitted parameters using only these two datasets by NmrLineGuru are very close to those using more datasets by NmrLineGuru or IDAP or TITAN. See the reference paper below for more details. However, using only 1 dataset to fit a model containing 3 or more states are not suggested, due to the high number of fitting parameters comparing to a 2-state model.

## More examples

For more examples, please refer to our publication:

> C Feng, EL Kovrigin and CB Post (2019). NmrLineGuru: Standalone and User-Friendly GUIs for Fast 1D NMR Lineshape Simulation and Analysis of Multi-State Equilibrium Binding Models. Submitted to Scientific Reports.
