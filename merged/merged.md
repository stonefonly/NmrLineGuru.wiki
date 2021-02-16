
# Home.md 

Please download, install, and start **NmrLineGuru** according to the repo page:   
<a target="_blank" href="https://github.com/stonefonly/NmrLineGuru">https://github.com/stonefonly/NmrLineGuru</a>  

The newest version is **2.1** with freshly added features. Please install the newest version before you try any examples in the tutorials.

After starting the software, a GUI selector will appear:

![](https://github.com/stonefonly/NmrLineGuru/raw/master/screenshots/1-GUI-selector.png)

You'll need to select the binding model and action (simulate or fit). Then the corresponding GUI will appear to simulate or fit NMR lineshape data with the specified model.

Please read the tutorials listed on the right side for how to correctly use these GUIs.

**Note:**  

**Please read "`0. common questions`" first for basic concepts and how to properly collect NMR titration data.**  

**Before you use NmrLineGuru for your own data or project, please repeat the example simulations/fittings in the tutorials and make sure you can reproduce the example results.**   

**This software simulate and fit 1D NMR lineshape. If your data is 2D, please use the sparky plugin to extract 1D, see "`7. Sparky plugin guide`". If it's already 1D, check our format guide "`8. Lineshape data format`" to make sure it is compatible.**

# 0.-Common-questions.md 

### What is the meaning of the following words in these tutorials: state, species, resonance, peak, line?

These are commonly used words in Multi-State Equilibrium Models and NMR titration studies:    
+ A `state` or `species` is a unique molecular structure formed in a binding equilibrium. For example: the apo or bound state of a protein with one binding site; the apo, singly ligated, or doubly ligated form of a protein with two binding sites; a protein in an inactive form or active form.    
+ A `resonance` or `peak` is the observed signal in a 1D or 2D NMR spectrum. In a protein 2D HSQC spectrum, it is usually from a residue bond (e.g. N-H bond) reflecting the exchanging `states` or `species` in equilibrium.    
+ A `Line` is a 1D spectral region or a 1D slice from a 2D spectrum for a resonance. In a NMR titration experiment, we have a line from each spectrum of each titration point for each interested resonance.  
+ Check <a target="_blank" href="https://www.nature.com/articles/s41598-019-52451-8/figures/3">`this link`</a> for some two-state lineshape examples shown in our paper. For each condition, there are 6 lines simulated for the same resonance corresponding to different titration points. The first line is for the purely apo state `P` while the last line is for the purely (or almost purely) saturated state `PL`. The lines for the intermediate states reflect both the P and PL states which are in equilibrium and their appearance is depending on both K<SUB>D</SUB> and k<sub>off</sub>. So both the thermodynamic and kinetic parameters can be determined by fitting the lineshape data.

### How to perform NMR titration experiments?

We typically have an isotope (usually 15N or 13C) labeled sample for one of the binding molecule (usually a protein, or P) and collect a NMR spectrum (1D or 2D, usually 2D HSQC) for the apo state. Then gradually add another binding molecule (usually unlabeled ligand, or L) to collect a series of spectra at each titration point with different L/P molar ratios.

**Here are some practical considerations for designing titration points:**  
+ A typical range for your total P concentration is 1-100 x K<SUB>D</SUB>. The maximal range is about 0.1-1000 x K<SUB>D</SUB>. You cannot capture the binding process very well if your total P concentration is less than 0.1 x K<SUB>D</SUB> or above 1000 x K<SUB>D</SUB>.  
+ You should add enough L (usually 2-10 x your total P concentration) to reach saturation or at least close to saturation for your last titration point.  
+ The intermediate titration points (between 0 and the final) should be well designed to capture the non-plateau region on the expected binding curve. There should be at least 5-8 intermediate titration points to help capture the whole binding process.

**The ligand could be added in different ways according to the solubility:**  
+ If the ligand can dissolve at above 10 x `the final ligand concentration of the last titration point`, a high-concentration ligand solution may be prepared in the SAME buffer as the protein by dialysis and gradually added to the protein sample. The sample volume change from the first to the last titration point should be less than 10% and the concentration at each titration point should be carefully re-calculated due to volume change.  
+ If the ligand can dissolve at above 2 x `the final ligand concentration of the last titration point`, a protein sample with 2 x `the final ligand concentration` may be prepared and gradually added to another protein sample which has no ligand. Both samples should be in the SAME buffer and have the same protein concentration. This is the preferred method for keeping constant protein concentration during titration.  
+ If the ligand can dissolve between 1-2 x `the final ligand concentration of the last titration point`, the previous method can still be used but will need more ligated protein sample. Or you can consider the following method.  
+ For other cases, the ligand should be dissolved in a buffer, dialyzed extensively against pure water to remove any salt, aliquoted in vials, and lyophilized. The protein sample will be sequentially mixed with the lyophilized ligand, centrifuged, and used to collect spectrum data for each titration point.

### What are the meanings of parameters in the GUIs?

Please read the corresponding tutorial for details and examples. If the parameter name is in blue, a tool-tip will show up after keeping your mouse pointer on it for 2 seconds.

### How to know if the fitting GUIs are running?

When a fitting GUI is running, the mouse pointer icon will change to a spinning wheel if your mouse pointer is positioned on the GUI window. Also you will see high CPU usage in the system monitor or task manager of your operating system.

### How long the fitting GUIs will run?

The time to fit lineshape data will grow rapidly if you  
+ fit many parameters without enough constrains, or  
+ use many input datasets for global fitting, or  
+ use Monte Carlo runs to estimate the 95% confidence intervals of fitting parameters.  

So it is better to perform some simple and small-scale tests first before the final production run, which may take hours or even tens of hours.

### What if a fitting runs much longer than expected?

Sometimes a fitting process may be stuck due to unexpected reasons. If you believe this is the case, you can terminate the session via Task Manager on Windows or the `kill <SESSION-ID>` command on Linux.  

Trying a different fitting algorithm may help solve the problem. Check more details about the fitting algorithms in the `2. Two state fitting` tutorial.

# 1.-Two-state-simulation.md 

The interface of the **`2-state simulation`** GUI looks like this:

![](2-sim/2-sim-interface.png)

The GUI is pretty self-explanatory. It shows the model, model assumptions, and example input parameters. You can change the default parameters as you want or try them immediately by clicking the **`Simulate!`** button. Below are example output using the example input parameters:  

![](2-sim/A10-NmrLine-50pts.png)

## Notes for the input fields and options

**Experimental conditions**: the total P or total L concentrations could be a single number (e.g. `300 uM` as shown for total P) if same for all titration points, or a full list (e.g. `0 100 200 300 600 900` as shown for total L) if different for all titration points. 

**Binding parameters** are the thermodynamic and kinetic constants for describing the binding system. We use equilibrium dissociation constant `K_D` and the kinetic off rate `k_off`. The on rate k_on will be automatically calculated. 

**Resonance parameters of each species** are specific for the resonance you want to simulate. They are all in `angular frequency` (i.e. rad/s, not Hertz; 1 Hertz = 2*Pi rad/s) to be consistent with the off-rate unit. Example input values are for a resonance named `A10` with native chemical shift at `0 rad/s` for the unbound (i.e. apo or free) `P` species and `500 rad/s` for the bound `PL` species; the line width is `100 rad/s` for both species. 

**Standard Deviation of Noise** at the level of 0.1 gives signal/noise (s/n) level about 50. Modern NMR spectra usually have s/n > 100. We used this low s/n to demonstrate the robustness of the fitting GUIs. Please change it to any value you prefer.

**Range of X axis (rad/s)** should be covering the range of your interest, or at least larger than the range containing the observable NMR species (e.g. from -200 to 700 rad/s to cover the range containing P at 0 and PL at 500 as shown in our example).

**Offset% between lines** determines how the simulated lineshape data are plotted along y axis in the output plot. It could be any value >= 0. For 0, the output lineshape data will be plotted in an overlapping way in the same y range; For a value >=100, they are totally separated along y and plotted from the bottom to top (as shown above); For a value between 0 and 100, they are partially overlapping along y axis. Below is example output with Offset% = 0 (other parameters are default values).

![](2-sim/A10-NmrLine-overlap.png)

**#points on each line** determines the number of data points to sample each simulated ideal lineshape line with the specified noise. The sampled data points will be equally spaced along x axis, plotted as dots in the output figure, and saved in text format for future use (e.g. fitting; see `output parameters` below).

**Display the simulated ideal lines only**: if selected, this option will hide the sampled data points in the output figure and plot only the ideal lineshape data as smooth lines. Example output with this option selected is shown below (other parameters are default values).

![](2-sim/A10-NmrLine-ideal.png)

**Generate the simulated concentration changes of each species**: if selected, this option will generate and plot the concentration change of each species during the titration process. Below is an example of the extra plot generated with this option selected (other parameters are default values).

![](2-sim/A10-Species.png)

**Output parameters**:  
+ The simulated output figures can be saved in different selected formats (.PNG, .EPS, and .FIG) in the specified folder.  
+ The sampled lineshape data points with noise can also be saved in .TXT format for future analysis (e.g. fitting) if the `TXT` box is ticked.  
+ If concentration change of each species is simulated, the data will also be saved in the same folder and same chosen formats as the simulated lineshape data.

## More examples

For more examples, please refer to our publications:

> Feng C, Kovrigin EL, Post CB (2019) NmrLineGuru: Standalone and User-Friendly GUIs for Fast 1D NMR Lineshape Simulation and Analysis of Multi-State Equilibrium Binding Models. Scientific Reports 9:16023.
<a target="_blank" href="https://doi.org/10.1038/s41598-019-52451-8">[DOI]</a>

> Feng C, Post CB (2016) Insights into the allosteric regulation of Syk association with receptor ITAM, a multi-state equilibrium. Phys Chem Chem Phys 18:5807–5818. 
<a target="_blank" href="https://doi.org/10.1039/c5cp05417f">[DOI]</a> 
<a target="_blank" href="https://drive.google.com/open?id=0B3uitI9T92-gaDhDdDU5WDhoT1U">[PDF]</a>

# 2.-Two-state-fitting.md 

The interface of the **`2-state fitting`** GUI looks like this:

![](2-fit/2-fit-interface.png)

The GUI is self-explanatory. It shows the model, model assumptions, and example input parameters. You can use the default parameters or change them as you want.

## General concept of lineshape fitting

The lineshape fitting procedure is the inverse of simulation. In simulation, you provide values for all parameters to predict the experimental lineshape. In fitting, you have the observed lineshape data and search the values of unknown parameters to best agree with the input lineshape data. The unknown parameters are usually the thermodynamic and/or kinetic constants of the assumed binding model.

## Notes for the input fields and options

**Options for input datasets - Select Folder**: this is where the experimental or simulated lineshape datasets locate. For example: `C:\data` on Windows or `/home/chao/data` on Linux. Click the `Select Folder` button to choose the folder or just copy & paste the path directly into the text box. 

**Note: You should choose the folder which contains the lineshape datasets but NOT a subfolder for a specific lineshape dataset. For example, after you download and unzip the example input files in the section below, choose the `data` folder which contains `A10_x_wx-NmrLine` but NOT `A10_x_wx-NmrLine` itself. This is for automatic global fitting if there are multiple lineshape datasets in the input folder.**

"**In Hz?**" is to tell the GUI whether the input data frequency unit is in Hz or rad/s. All GUIs use rad/s internally to be compatible with the k_off rates. If the input data are generated by the simulation GUIs, it's already in rad/s; if the input data are exported from other software (e.g. Sparky), it is likely in Hz. Check this box only if your data are in Hz. See `8. Lineshape data format` for more details about the input data format.

**Experimental conditions of the datasets** is similar to those options in the simulation GUIs. The total P or total L concentrations can be a single number (e.g. `300 uM` as shown for total P) if same for all titration points, or a full list (e.g. `0 100 200 300 600 900` as shown for total L) if different for all titration points.

**Model parameters to fit or fix**: These are the unknown thermodynamic and kinetic constants of the assumed binding model. These parameters will be searched in a range to find the best value consistent with the input lineshape datasets. To fit them, please select `Fit it` and specify the initial guess (initial), minimal possible value (min), and maximal possible value (max) for each parameter. If the parameter value is already known, click `Fix it` and input the known value. Reducing the number of fitting parameters and narrowing the search ranges will help the searching algorithm to converge better and faster.

**Note: The search ranges for the values of K_D and k_off parameters should be reasonably narrow if possible. Practically it’s very hard to distinguish K_D values BEYOND the range from ~0.1 uM to several mM and k_off values BEYOND the range from ~1 to 10000 1/s, even if using high-resolution NMR spectra. So if you use very low or high search limits, the algorithm may find many equally good fitting results and it may just randomly choose one or be stuck somewhere.**

**Note2: If the fitted value for K_D or k_off parameter is very close to the minimal or maximal limit of your specified search range, it may indicate that the fitted value is NOT optimal due to small search range. Please try to change the limit which it hits to see if you can get better fitting, simply by checking the fitted lines or the `Total sum of squares` value in the `fitting-statistics.txt` file in the output folder.**

**Correction factors to fit or fix (optional)**: These are optional parameters to correct experimental uncertainty or noise. 

+ **L_coefficient**: correction factor for uncertain ligand concentrations. If you are not sure about the ligand stock concentration and thus the total L concentrations input above, you can choose to fit this correction factor. So the true total L concentrations will be your input values multiplied by the fitted value of this correction factor. If the fitted value is substantially different from 1, it means your input concentrations are indeed not accurate.

+ **baseline_offset**: correction factor for noisy baseline of the input lineshape data. If your experimental lineshape data are noisy and the baseline is substantially deviate from 0, you can choose to fit this correction factor. So the fitting algorithm will shift the predicted lineshapes up or down to better align with your input lineshapes when searching the best-fit values for the unknown parameters. If the fitted value substantially deviates from 0, it means the baseline of your experimental lineshape data is indeed off from 0.

**Fitting options**:

+ **which fitting algorithm to use**: By default, we recommend the fast Newton algorithms with bounds, `Newton-active-set` or `Newton-interior-point`. However, these algorithms tend to trap in local optima so you may need to try different initial values. `Simplex` is also a local-searching algorithm which may work better sometimes than the Newton algorithms, but it will **ignore the boundaries** of fitting parameters (i.e. those `min` and `max` values specified above) and can get unrealistic values. `GlobalSearch`, `MultiStart`, and `DirectSearch` are global-searching algorithms which find the global optimum better but they can be very slow. For details of each algorithm, please refer to online manuals of MATLAB. For trying different algorithms, we recommend the order in which they are listed in the GUI.

+ **Use Monte Carlo to generate the 95% confidence intervals of fitting parameters**: If selected, the input spectral slice data will be resampled by adding random noisy and re-fit for at least 50 times to determine the 95% confidence interval (CI) of fitting parameters. The noise level is based on either the specified `Standard Deviation of Noise` for simulated datasets or the `actual spectral noise` for experimental datasets. Note that Monte Carlo can only determine fitting errors. To determine experimental errors, multiple experiments should be performed and processed independently. The variance from experimental errors is generally larger than that from fitting errors. If multiple experimental datasets are available, results from their independent best-fitted values should be used to determine the uncertainty of the fitted parameters.

**Output parameters**: select output formats (PNG, EPS, FIG and TXT) and location. Default output formats are PNG, EPS, and TXT. 

## Example input data and fitted results

The following links point to zipped `Data` folders containing example input lineshape datasets and output fitted results. So the `Data` folder is both the input folder and the output folder. Download, unzip, and try them to see how it works before fitting your own data.

**Note**: the example 2-state lineshape datasets below were generated with the **`2-state simulation GUI`**. So the frequency unit is already **`rad/s`**. Do NOT tick the **`In Hz`** box in the fitting GUI when you fit them.

1. [Single dataset (best fit only)](2-fit/example1.zip): 

+ There is only 1 input lineshape dataset `A10_x_wx-NmrLine` (simulated with the 2-state simulation GUI and default parameters). 
+ Other files are outputs from fitting this dataset with the 2-state fitting GUI and default parameters: automatic lorentzian line fit results for the first and last lines to estimate the center frequency (w0) and line width (dw) of the resonance for the pure free (P) and bound (PL) states; plot for the fitted lines vs. the raw data points of all input lines; fitted parameter values (K_D and/or k_off); fitting statistics (R^2 and sum of squares).
+ The optimization algorithm only runs once to search the best-fit parameter values satisfying the input dataset. There are **No** Monte Carlo resampling and re-fit runs to determine the 95% CI of the fitted parameter values.

2. [Single dataset with Monte Carlo](2-fit/example2.zip):

+ Input dataset and most of the output files are the same as Example 1.
+ Only difference is that the `"Monte Carlo"` option was selected in the GUI so input data were automatically resampled and re-fit for at least 50 times to determine the 95% CI of the fitted parameter values.
+ The low and high boundaries of the determined 95% CI are reported together with the best-fit values for each fitted parameter. You can report the 95% CI as X +- Y: X is the mean of the fitted low and high boundaries; Y is the half width of the 95% CI range. 

3. [Single dataset and fitting line frequency/width](2-fit/example3.zip):
+ Input dataset and most of the output files are the same as Example 1.
+ Only difference is: if you suspect that the automatic lorentzian line fit for the last line (and/or the first line) is not enough to get the correct center frequency (w0) and line width (dw) values of the resonance for the pure bound PL state (and/or the pure free P state), you can specify these values by creating a text file `PL.txt` (and/or `P.txt`) in the corresponding lineshape dataset folder (e.g. `A10_x_wx-NmrLine` here). 
+ This example dataset contains a `PL.txt` in the dataset folder `A10_x_wx-NmrLine`. The `PL.txt` contains two rows:   
`400 600`  
`90 110`   
This is to tell the fitting program to search the optimal center frequency value between 400 and 600 rad/s and the optimal line width value between 90 and 110 rad/s for the `PL` state of this `A10_x_wx-NmrLine` resonance, instead of using the estimated values from the automatic lorentzian line fit. If the two values in the same row are the same, it's to tell the program to fix the frequency/width at the specified value instead of searching it.
+ The best frequency/width values are reported in the same `fitted-parameters.txt` along with other fitted thermodynamic and/or kinetic parameters.
+ You can choose to fit the center frequency and/or line width of any state for any lineshape dataset. When you have multiple lineshape datasets, just put the constrain file (e.g. `PL.txt` shown above) for the corresponding state in the corresponding lineshape dataset folder.

4. [Multiple datasets and global fitting](2-fit/example4.zip):
+ This example differs from Example 1 by having another input lineshape dataset `D22_x_wx-NmrLine`.
+ The two input lineshape datasets (`A10_x_wx-NmrLine` and `D22_x_wx-NmrLine`, each for a resonance) have the same experimental conditions and thermodynamic/kinetic parameters but different center frequency/line width, i.e. they are different resonances observed for the same molecule in the same experiment.
+ The program performs automatic lorentzian line fit (or read in any constrain file it can find for center frequency/line width; see `Example 3` above) for each lineshape dataset separately and fit the thermodynamic/kinetic parameters globally.
+ The fitted parameter values for each dataset, both the shared thermodynamic/kinetic parameters and the resonance-specific center frequency/line width parameters (if any), are reported in the same `fitted-parameters.txt`.
+ You can have any number of lineshape datasets in the input data folder (**slow fitting if too many datasets**) and the global fitting will be automatically performed using all of them.

After going through the examples above, please feel free to use any combinations of the demonstrated options to fit your data:  

+ Single dataset (individual fitting) or multiple datasets (global fitting)  
+ Best fit only (the default) or Monte Carlo  
+ Automatic lorentzian line fit (the default) or fitting center frequency/line width of any state for any resonance  

It is better to globally fit several lineshape datasets with the default options first to have an idea about the data. Then remove noisy datasets and try the good ones again. Fit the center frequency and/or line width of any state for any dataset if necessary to improve the results, especially when the last titration point is not saturated.

## More examples

For more examples, please refer to our publications:

> Feng C, Kovrigin EL, Post CB (2019) NmrLineGuru: Standalone and User-Friendly GUIs for Fast 1D NMR Lineshape Simulation and Analysis of Multi-State Equilibrium Binding Models. Scientific Reports 9:16023.
<a target="_blank" href="https://doi.org/10.1038/s41598-019-52451-8">[DOI]</a>

> Feng C, Post CB (2016) Insights into the allosteric regulation of Syk association with receptor ITAM, a multi-state equilibrium. Phys Chem Chem Phys 18:5807–5818. 
<a target="_blank" href="https://doi.org/10.1039/c5cp05417f">[DOI]</a> 
<a target="_blank" href="https://drive.google.com/open?id=0B3uitI9T92-gaDhDdDU5WDhoT1U">[PDF]</a>

# 3.-Three-state-simulation.md 

The interface of the **`3-state simulation`** GUI looks like this:

![](3-sim/3-sim-interface.png)

The GUI is pretty self-explanatory. It shows the model, model assumptions, and example input parameters. You can change the default parameters as you want or try them immediately by clicking the **`Simulate!`** button. Below are example output using the example input parameters:  

![](3-sim/A10-NmrLine.png)

## Notes for the input fields and options

Please see the **`1. Two state simulation`** tutorial for general options and usage of the simulation GUIs.

The `3-state` model contains a ligand binding step (A) followed by an isomerization step (B). See the model shown above. It has some unique features:

+ Equilibrium of the ligand binding step depends on ligand concentration but that of the isomerization step does not. 
+ The ligand binding step is described by an equilibrium dissociation constant `K_D` and the kinetic off rate `k_off`.
+ The isomerization step is described by an equilibrium isomerization constant `K_eq` (defined by [PL]/[P'L]) and the kinetic reverse rate `k_rev`.

With the 3-state model, a resonance can have 3 states corresponding to the 3 NMR observable species (P, PL and P'L). These states can have different or similar center frequency values (w0_P, w0_PL, and w0_P'L) and line width values (dw_P, dw_PL, and dw_P'L).

To simulate the NMR lineshape of a resonance, both the thermodynamic/kinetic parameters (K_D, K_eq, k_off, and k_rev) and the resonance-specific parameters (w0_\* and dw_\*) are needed.

## More examples

For more examples, please refer to our publications:

> Feng C, Kovrigin EL, Post CB (2019) NmrLineGuru: Standalone and User-Friendly GUIs for Fast 1D NMR Lineshape Simulation and Analysis of Multi-State Equilibrium Binding Models. Scientific Reports 9:16023.
<a target="_blank" href="https://doi.org/10.1038/s41598-019-52451-8">[DOI]</a>

> Feng C, Post CB (2016) Insights into the allosteric regulation of Syk association with receptor ITAM, a multi-state equilibrium. Phys Chem Chem Phys 18:5807–5818. 
<a target="_blank" href="https://doi.org/10.1039/c5cp05417f">[DOI]</a> 
<a target="_blank" href="https://drive.google.com/open?id=0B3uitI9T92-gaDhDdDU5WDhoT1U">[PDF]</a>

# 4.-Three-state-fitting.md 

The interface of the **`3-state fitting`** GUI looks like this:

![](3-fit/3-fit-interface.png)

The GUI is self-explanatory. It shows the model, model assumptions, and example input parameters. You can use the default parameters or change them as you want.

## Notes for the input fields and options

Please see the **`2. Two state fitting`** tutorial for general options and usage of the fitting GUIs.

Please see the **`3. Three state simulation`** tutorial for the meanings of parameters in the 3-state model.

## Example input data and fitted results

### - Background

The experimental lineshape data for E22A CsnN174 chitosanase binding with the chitosan hexamer substrate (GlcN)6 were used to compare the fitting quality of NmrLineGuru to two other packages, IDAP and TITAN. Data from multiple peaks were globally fitted in all three cases. See the reference paper below for more details.

![](3-fit/kovrigin-data-fittings.png)

The experimental lineshapes shown above (especially W28) resemble a 3-state simulation in the reference paper, with one peak shifting and deceasing intensity and another peak gradually showing up. This behavior indicates that the underlying mechanism is fast ligand binding coupled with slow isomerization (3-state model), consistent with the reported analysis. Global fitting of the selected 1D spectral slices by NmrLineGuru gave similar thermodynamic and kinetic parameters to those from IDAP and TITAN within experimental error limits.

### - Example input data and settings

For the purpose of demonstration, the raw 1D lineshape data for W28 and G43 and the fitted parameters with NmrLineGuru using only these two datasets are provided in the following zipped folder:

[Click to download the example 3-state lineshape data and fitted results](3-fit/example-3-state.zip)

The two example datasets are globally fitted with the 3-state fitting GUI in NmrLineGuru using the following settings after inspecting the raw lineshape data:

![](3-fit/kovrigin-data-settings.png)

**Please note that:**

These example 3-state lineshape datasets were exported from experimental 2D HSQC spectra with the Sparky plugin. The frequency unit is **Hz**. So we must tick the **`In Hz`** box in the fitting GUI before fit them.

Due to the existence of multiple states (`PL` and `P'L`) in the last line of each dataset, the center frequency and line width values of the `PL` and `P'L` states for each dataset CANNOT be automatically estimated by the fitting algorithm (those values of the free `P` state CAN still be automatically estimated based on the first line for each dataset). So you need to specify these values (a fixed value or a search range) by creating special text files `PL.txt` and `P'L.txt` in the corresponding dataset folder (e.g. `G43N-HN_x_w1` and `W28N-HN_x_w2` here). 

For example, the `PL.txt` in the `G43N-HN_x_w1` folder contains the following two rows:    
34000 34200   
120 200   

This is to tell the fitting program to search the optimal center frequency between 34000 and 34200 rad/s and optimal line width between 120 and 200 rad/s for the `PL` state of this `G43N-HN_x_w1` resonance. If the two values a line are the same, it's to tell the program to fix the corresponding parameter at the specified value instead of searching it. Check the `PL.txt` and `P'L.txt` files in each dataset to see how they work.

The globally fitted parameters using only these two datasets by NmrLineGuru are very close to those using more datasets by NmrLineGuru or IDAP or TITAN. See the reference paper below for more details. However, using only ONE dataset to fit a model containing 3 or more states are not suggested, due to the high number of fitting parameters compared with a 2-state model.

## More examples

For more examples, please refer to our publications:

> Feng C, Kovrigin EL, Post CB (2019) NmrLineGuru: Standalone and User-Friendly GUIs for Fast 1D NMR Lineshape Simulation and Analysis of Multi-State Equilibrium Binding Models. Scientific Reports 9:16023.
<a target="_blank" href="https://doi.org/10.1038/s41598-019-52451-8">[DOI]</a>

> Feng C, Post CB (2016) Insights into the allosteric regulation of Syk association with receptor ITAM, a multi-state equilibrium. Phys Chem Chem Phys 18:5807–5818. 
<a target="_blank" href="https://doi.org/10.1039/c5cp05417f">[DOI]</a> 
<a target="_blank" href="https://drive.google.com/open?id=0B3uitI9T92-gaDhDdDU5WDhoT1U">[PDF]</a>

# 5.-Four-state-simulation.md 

The interface of the **`4-state simulation`** GUI looks like this:

![](4-sim/4-sim-interface.png)

The GUI is pretty self-explanatory. It shows the model, model assumptions, and example input parameters. You can change the default parameters as you want or try them immediately by clicking the **`Simulate!`** button. Below are example output using the example input parameters:  

![](4-sim/A10-NmrLine.png)

## Notes for the input fields and options

Please see the **`1. Two state simulation`** tutorial for general options and usage of the simulation GUIs.

The `4-state` model contains 4 ligand binding steps (A1, B2, B1, and A2) and 4 NMR observable species (P, PL, LP, and LPL). See the model shown above. It can be understood in the following way:  
+ The free or apo molecule P has two binding sites, `A` and `B`.  
+ Site A can bind a ligand L first (step A1) to form the intermediate PL species and then site B binds another L (step B2) to form the final LPL species.  
+ Alternatively, site B can bind a ligand L first (step B1) to form the intermediate LP species and then site A binds another L (step A2) to form the final LPL species.  
+ Each of the four binding steps is described by an equilibrium dissociation constant `K_D` and the kinetic off rate `k_off`.  
+ Due to the principle of thermodynamic cycles, only three of the four equilibrium dissociation constants are needed and the fourth can be calculated based on the other three.  
+ If the two binding sites are independent, i.e. no cooperativity, steps A1 and A2 should have the same K_D and k_off values. So are steps B1 and B2.  
+ In addition, the two binding sites can have similar or different binding affinities and kinetic off rates, depending on how similar the two sites are.

With the 4-state model, a resonance can have 4 states corresponding to the 4 NMR observable species (P, PL, LP and LPL). These states can have different or similar center frequency values (w0_P, w0_PL, w0_LP, and w0_LPL) and line width values (dw_P, dw_PL, dw_LP, and dw_LPL). 

To simulate the NMR lineshape of a resonance, both the thermodynamic/kinetic parameters (three K_D values and four k_off values) and the resonance-specific parameters (w0_\* and dw_\*) are needed.

## More examples

For more examples, please refer to our publications:

> Feng C, Kovrigin EL, Post CB (2019) NmrLineGuru: Standalone and User-Friendly GUIs for Fast 1D NMR Lineshape Simulation and Analysis of Multi-State Equilibrium Binding Models. Scientific Reports 9:16023.
<a target="_blank" href="https://doi.org/10.1038/s41598-019-52451-8">[DOI]</a>

> Feng C, Post CB (2016) Insights into the allosteric regulation of Syk association with receptor ITAM, a multi-state equilibrium. Phys Chem Chem Phys 18:5807–5818. 
<a target="_blank" href="https://doi.org/10.1039/c5cp05417f">[DOI]</a> 
<a target="_blank" href="https://drive.google.com/open?id=0B3uitI9T92-gaDhDdDU5WDhoT1U">[PDF]</a>

# 6.-Four-state-fitting.md 

The interface of the **`4-state fitting`** GUI looks like this:

![](4-fit/4-fit-interface.png)

The GUI is self-explanatory. It shows the model, model assumptions, and example input parameters. You can use the default parameters or change them as you want.

## Notes for the input fields and options

Please see the **`2. Two state fitting`** tutorial for general options and usage of the fitting GUIs.

Please see the **`5. Four state simulation`** tutorial for the meanings of parameters in the 4-state model.

## Example input data and fitted results

### - Background

The Syk tandem SH2 domain fragment (tSH2) contains two SH2 domains and either domain can bind to a phosphotyrosine peptide, N-IHP [Ac-PD(pY)EPIRKG-NH2], with a sequence derived from the CD3ε chain of the T cell receptor. tSH2 was titrated with N-IHP and the binding process was monitored by 15N-1H HSQC experiments (see panels a,b below). Although the lineshapes look like 2-state exchange, it is demonstrated that the 2-state model cannot fit the data (see panels c,d below). The lineshapes of resonances from both domains (proton-dimension slices for G32, L37, H61, A74, F106, D175, G184, and G210; nitrogen-dimension slices for L52, Y73, L192, C205, and S244) are then globally fitted with the 4-state model assuming two independent binding sites and the 4-state model fits the data well (see panels e,f below). The fitted equilibrium dissociation constants are 730 ± 20 and 69 ± 4 µM and the fitted off rates are 1800 ± 300 and 380 ± 20 s<sup>-1</sup> (mean ± SD of fitted values from two independent experiments), for the N- and C-terminal SH2 domains binding N-IHP, respectively.

![](4-fit/4-fit-example.png)

Please see the following reference for more details:

> Feng C, Post CB (2016) Insights into the allosteric regulation of Syk association with receptor ITAM, a multi-state equilibrium. Phys Chem Chem Phys 18:5807–5818. 
<a target="_blank" href="https://doi.org/10.1039/c5cp05417f">[DOI]</a> 
<a target="_blank" href="https://drive.google.com/open?id=0B3uitI9T92-gaDhDdDU5WDhoT1U">[PDF]</a>

### - Understand the system

The interactions between tSH2 and N-IHP can be described by the following chart:

![](4-fit/4-fit-chart.png)

The two domains (N- and C-terminal SH2; labeled as N or C in the figure) are assumed to bind independently so there are only two equilibrium dissociation binding constants (K_N and K_C) and the corresponding off rates. There are in total 4 possible binding states: both domain unbound (NC), one domain bound (N<sup>L</sup>C or NC<sup>L</sup>), and both domains bound (N<sup>L</sup>C<sup>L</sup>). 

This chart can be translated to the general 4-state binding model as follows:

![](4-fit/4-fit-chart2.png)

So the steps A1 and A2 will have same parameters, so are steps B1 and B2.

### - Example input data and settings

For the purpose of demonstration, we provide four lineshape datasets for tSH2 binding N-IHP (proton-dimension slices for A74 and F106 in the N domain and D175 and G210 in the C domain) and the fitted parameters with NmrLineGuru using only these datasets in the following zipped folder:

[Click to download the example 4-state lineshape data and fitted results](4-fit/example-4-state.zip)

The four example datasets are globally fitted with the 4-state fitting GUI in NmrLineGuru using the following settings after inspecting the raw lineshape data:

![](4-fit/4-fit-settings.png)

**Please note that:**    

These example 4-state lineshape datasets were exported from experimental 2D HSQC spectra. The frequency unit is **Hz**. So we must tick the `In Hz` box in the fitting GUI before fit them. 

Do NOT try to use Monte Carlo to generate the 95% confidence intervals of fitting parameters with these example 4-state lineshape datasets, because they do NOT contain noise information. 

+ `K_D(A2)` is constrained to have the same value as `K_D(A1)` by ticking the `=A1?` box.     
+ `K_D(B2)` will be automatically constrained to have the same value as `K_D(B1)` due to the principle of thermodynamic cycles.
+ `k_off(A2)` is constrained to have the same value as `k_off(A1)`.    
+ `k_off(B2)` is constrained to have the same value as `k_off(B1)`.    

Fitting with the `Newton-active-set` algorithm tend to stuck in local minima (NOT globally optimal parameter values) for this particular case, so we use the `Newton-interior-point` algorithm instead.

### - Extra constrains for fitting

Due to the existence of multiple states (`PL`, `LP`, and `LPL`) in the last line for each dataset, the center frequency and line width values of the `PL`, `LP`, and `LPL` states for each dataset CANNOT be automatically estimated by the fitting algorithm (those values of the free `P` state CAN still be automatically estimated based on the first line for each dataset). 

So we need to specify these values (a fixed value or a search range) by creating special text files `PL.txt`, `LP.txt` and `LPL.txt` in the corresponding dataset folder (e.g. `A74N-HN_x_w2`,  `F106N-HN_x_w2`, `D175N-HN_x_w2`, and `G210N-HN_x_w2` here). See examples for this type of constrain files in the `2. Two state fitting` and `4. Three state fitting` tutorials.

Meanwhile, due to the very nature of this binding system, it can be found that:    

+ A ligand binding affects only the bound domain because each domain is assumed to bind independently.   
+ So for an N-domain resonance (e.g. A74 or F106), the `P` and `PL` states are the same (both unbound for that resonance) while the `LP` and `LPL` states are the same (both bound for that resonance).    
+ For a C-domain resonance (e.g. D175 or G210), the `P` and `LP` states are the same (both unbound for that resonance) while the `PL` and `LPL` states are the same (both bound for that resonance).    

To add the special constrains above:   

+ We create empty files named `PL=P.txt` and `LP=LPL.txt` in the `A74N-HN_x_w2` and `F106N-HN_x_w2` dataset folders.   
+ We create empty files named `LP=P.txt` and `PL=LPL.txt` in the `D175N-HN_x_w2` and `G210N-HN_x_w2` dataset folders.   
+ Either `A=B.txt` or `B=A.txt` works in the same way for this type of constrain files. 

Check the constrain files in the example 4-state lineshape datasets downloaded from the link above to see how they work. 

The globally fitted parameters using only these 4 example datasets by NmrLineGuru are very close to those using all 13 datasets (7 from the N domain and 6 from the C domain) reported in our paper. However, using only ONE dataset for each domain to fit the 4-state model is not suggested, due to the high number of fitting parameters compared with a 2-state model.

## More examples

For more examples, please refer to our publications:

> Feng C, Kovrigin EL, Post CB (2019) NmrLineGuru: Standalone and User-Friendly GUIs for Fast 1D NMR Lineshape Simulation and Analysis of Multi-State Equilibrium Binding Models. Scientific Reports 9:16023.
<a target="_blank" href="https://doi.org/10.1038/s41598-019-52451-8">[DOI]</a>

> Feng C, Post CB (2016) Insights into the allosteric regulation of Syk association with receptor ITAM, a multi-state equilibrium. Phys Chem Chem Phys 18:5807–5818. 
<a target="_blank" href="https://doi.org/10.1039/c5cp05417f">[DOI]</a> 
<a target="_blank" href="https://drive.google.com/open?id=0B3uitI9T92-gaDhDdDU5WDhoT1U">[PDF]</a>

# 7.-Sparky-plugin-guide.md 

The input lineshape datasets for NmrLineGuru fitting GUIs can be either simulated data from the simulation GUIs, or 1D slices from any NMR spectral software, as long as they are text files compatible with the **`8. Lineshape Data format`**.

For users’ convenience, a plugin for exporting data from 2D spectra is provided and integrated in the **NMRFAM distribution of Sparky** (Goddard TD & Kneller DG, University of California, San Francisco), the most popular NMR spectral visualization tool. In this tutorial, we demonstrate how to use this Sparky plugin to extract 1D slices from 2D spectra.

Please first download and install Sparky from the NMRFAM website:    
<a target="_blank" href="https://nmrfam.wisc.edu/nmrfam-sparky-distribution/">https://nmrfam.wisc.edu/nmrfam-sparky-distribution/</a>

Before using the Sparky plugin, you need to:    

+ Open all NMR spectra corresponding to different titration points from the same titration experiment. Don't open irrelevant spectrum.    
+ Select one spectrum (usually the first one) and overlay all the other spectra onto it. 
+ Make sure the window displaying your selected spectrum and overlay is the current and active window.

Then invoke the Sparky plugin by keyboard shortcut `z5` or clicking `Extensions -> Peak -> IDAP 1D NMR`. The plugin's main interface window looks like this:

![](plugin/1.png)

Click `Assign indices` and a new window pops up as follows:    

+ Click `Setup...` and assign continuous integer index to the spectra from 1. Make a note of the assigned index and the corresponding experimental conditions for each spectrum. `NmrLineGuru` will read in the exported data in the same order.
+ The `Relative scale on plots` field is irrelevant. Leave it as-is.
+ Quite the `Spectra series v.1` window by clicking `OK`.
+ Quite the `Displaying the peak heights...` window by clicking `Close`.

![](plugin/2.png)

![](plugin/3.png)

Now make sure your pointer mode is "`Select`" (keyboard shortcut F1). Click or drag a box to **select a peak for integration**. The peak you choose for fitting must show substantial changes in at least one dimension during titration. A selected peak is indicated by "x" surrounded by a square:

![](plugin/4.png)

Hit `Set current peak` button on the `IDAP 1D NMR` window and it will display the `Current peak` name as your selected peak:

![](plugin/5.png)

Next use mouse to drag a box to contain peaks for the SAME resonance from different spectra in the overlaid spectra window, like the boxed region for `A74` shown below in dots. The box should be big enough to include the peaks and some background region but NOT too big to include signal from other resonances.

![](plugin/4b.png)

After drag the box and release your mouse, the box will disappear and the plugin window will show the selected region:

![](plugin/6.png)

Now click `Remove w1` (or `Remove w2`) under `Integrate SAME region in all spectra at once` to integrate the w1 (or w2) dimension. So the export 1D slices contain only the w2 (or w1) dimension. 

**Note: we suggest you KEEP the dimension in which a peak shows substantial changes. If both dimensions work, we suggest you keep the proton dimension which usually has higher resolution.**

In this example, w1 is the 15N dimension and w2 is the 1H dimension for resonance `A74N-HN`. After remove the w1 dimension, the exported 1D slices for this resonance will be the integrated spectral intensity separated only along the 1H (w2) dimension of the SAME selected region for all spectra. A pop-up window will show after exporting data for each spectrum:

![](plugin/7.png)

The plugin window will also display the save dataset name:

![](plugin/8.png)

The dataset is saved in a folder named **`Data_for_IDAP`** in the Sparky working directory, or in the sparky project file folder if a project file was used to load the spectra. 

For the actual data format, please refer to `8. Data format guide`.

You can export 1D slice data for as many resonances as you need. For each resonance, just REPEAT the above steps from **`selecting a peak for integration`**. 

**Please note that:** 

If you want to export a resonance in a crowded region where many other resonances are close by, it may be hard to use the same integration box for all spectra after the `select a peak` and `Set current peak` step. If this is the case, you may:

+ Select an integration box in ONE spectral window and click the buttons under `Integrate region in ONE spectrum at time` to integrate the resonance for ONLY that spectrum.
+ Select a DIFFERENT integration box in the NEXT spectral window and click the buttons under `Integrate region in ONE spectrum at time` to integrate the resonance for ONLY that spectrum. 
+ REPEAT this process for the same resonance in other spectra one by one.

# 8.-Lineshape-data-format.md 

A lineshape dataset contains 1D slices of the interested region of NMR spectra for a resonance at different titration points. NmrLineGuru uses simple text format for lineshape dataset, the same format as IDAP (http://lineshapekin.net).

An NmrLineGuru lineshape dataset could be from the simulation GUIs of NmrLineGuru, or exported from experimental spectra with any NMR spectral software. For example, datasets exported from Sparky using our plugin, see `7. Sparky plugin guide`. 

An NmrLineGuru lineshape dataset is a structured folder, named as `*_x_w*`. For example, the following folder names are all legal:    
`A74N-HN_x_w2`    
`A74N-HN_x_w1`    
`A74_x_wx-NmrLine`    

`A74` denotes the resonance name, `_x_w2` or `_x_w1` denotes the KEPT (i.e. NOT removed) dimension during integration with the Sparky plugin. `_x_wx` means this is a dataset created with the simulation GUIs of NmrLineGuru.

Inside the folder, there are txt files named from `1.txt` to `N.txt`, where N is the number of titration points. There is also a `points_list.txt` file to denote which titration-point file to use. For example, if there are 6 titration points, `points_list.txt` will contain the following rows:    
`1`    
`2`    
`3`    
`4`    
`5`    
`6`    
Removing a row means the corresponding titration-point file is bad and that file will NOT be used for fitting.

Each titration-point file (e.g. `1.txt`) contains a simple space-delimited table with 3 columns. For example:    
`5368.733245	65003.177002	136847.360223`    
`5372.834725	-29140.740234	136847.360223`    
`5376.936206	69645.587891	136847.360223`    
`5381.037686	516731.678223	136847.360223`    
`5385.139167	1436360.661133	136847.360223`    
......

The first column is frequency. NmrLineGuru internally uses `rad/s` for frequency to be consistent with the off rates. If the data are created with the simulation GUIs of NmrLineGuru, the frequency is already in `rad/s`. However, if the data are exported from experimental spectra with any NMR spectral software (e.g. Sparky), the frequency is usually in `Hz`. For this example, it is in `Hz`.

The second column is spectrum intensity at the corresponding frequency. For 1D slices exported from 2D spectra, the intensity is calculated by integrating along the unwanted dimension and keeping only the wanted dimension.

The third column is intensity error. For simulated lineshape datasets created with the simulation GUIs of NmrLineGuru, this is the value of `Standard Deviation of Noise` input by a user in the simulation GUIs. For experimental lineshape datasets, this is the Standard Deviation of Noise level estimated from baseline by the NMR spectral software (e.g. Sparky).

**Note: the third column for intensity error is optional. It's only needed if you choose to use Monte Carlo to generate the 95% confidence intervals of fitting parameters in the fitting GUIs. Otherwise, this column can be missing in the titration-point files of a lineshape dataset.**

**Note2: if the third column for intensity error is missing in a titration-point file, it will be assume to be 0.1 by NmrLineGuru by default.** 

For more examples, please check the provided example input datasets for the fitting GUIs in the tutorials.
