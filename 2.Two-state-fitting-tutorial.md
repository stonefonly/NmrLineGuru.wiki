The interface of the **`2-state fitting`** GUI looks like this:

![](2-fit/2-fit-interface.png)

The GUI is pretty self-explanatory. It shows the model, model assumptions, and example input parameters. You can use the default parameters or change them as you want.

## General concept of fitting

The lineshape fitting procedure is the inverse of simulation. In simulation, you provide values for all parameters to predict the experimental lineshape. In fitting, you have the observed lineshape data and search the values of unknown parameters to best agree with the lineshape data. The unknown parameters are usually the thermodynamic and kinetic constants of the assumed binding model.

## Notes for the input fields and options

**Options for input datasets - Select Folder**: this is where the experimental or simulated lineshape datasets locate. For example: `C:\data` on Windows or `/home/chao/data` on Linux. Click the `Select Folder` button to choose the folder or just copy-paste the path directly into the text box.

**Experimental conditions of the datasets** is similar to those options in the simulation GUIs. The total P or total L concentrations can be a single number (e.g. `300 uM` as shown for total P) if same for all titration points, or a full list (e.g. `0 100 200 300 600 900` as shown for total L) if different for all titration points.

**Model parameters to fit or fix**: These are the unknown thermodynamic and kinetic constants of the assumed binding model. These parameters will be searched in a range to find the best value consistent with the input lineshape datasets. To fit them, please select `Fit it` and specify the initial guess (initial), minimal possible value (min), and maximal possibl evalue (max) for each parameter. If the parameter value is already known, click `Fix it` and input the known value. Reducing the number of fitting parameters and narrowing the search ranges will help the searching algorithm to converge better/faster.

**Correction factors to fit or fix (optional)**: These are optional parameters to correct experimental uncertainty or noise. 

+ **L_coefficient**: correction factor for uncertain ligand concentrations. If you are not sure about the ligand stock  concentrations and thus the total L concentrations input above, you can choose to fit this correction factor. So the true total L concentrations will be your input values multiplying the fitted value of this correction factor. If the fitted value is substantially different from 1, it means your measured concentrations are indeed not accurate.

+ **baseline_offset**: correction factor for noisy baseline of the input lineshape data. If your experimental lineshape data are noisy and the baseline is substantially deviate from 0, you can choose to fit this correction factor. So the searching algorithm will shift input lineshapes up or down to better align with the predicted lineshapes when searching the best-fit values for unknown parameters. If the fitted value is substantially different from 0, it means the baseline of your experimental lineshape data is indeed off from 0.

**Fitting options**:

+ **which fitting olgorithm to use**: By default, we recommand the fast Newton algorithms with bounds, `Newton-active-set` or `Newton-interior-point`. However, these algorithms tend to trap in local optima so may need to try different initial values. `simplex` is also a local-searching algorithm which may work better sometimes than the Newton algorithms, but it will *ignore the boundries* of fitting paraemters (i.e. those `min` and `max` values specified above) and can get unrealistic values. `GlobalSearch`, `MultiStart`, and `DirectSearch` are global-searching algorithms which find global optimum better but can be very slow. For details of each algorithm, please refer to online manuals of MATLAB. For trying different algorithms, we recommand the order in which they are listed.

+ **Use Monte Carlo to generate the 95% condidence intervals of fitting parameters**: If selected, the input spectral slice data will be resampled by adding random noisy and re-fit for at least 50 times to determine the 95% condidence interval (CI) of fitting parameters. The noise level is based on either the specified "Standard Deviation of Noise" for simulated datasets or the actural spectral noise for experimental datasets. Note that Monte Carlo can only determine fitting errors. To determine experimental errors, multiple experiments should be performed and processed independently. The variance from experimental errors is generally larger than that from fitting errors. If multiple experimental datasets are available, results from their independent best-fitted values should be used to determine uncertainty for the fitted parameters.

**Output parameters**: select output formats (PNG, EPS, FIG and TXT) and location. Default output formats are PNG, EPS, and TXT. 

## Example input data and fitted results

The folloiwng links point to zipped `Data` folder containing both example input lineshape datasets and output fitted results. So this `Data` folder is both the input folder and the output folder.  Download, unzip, and try to see how it works.

1. [single dataset (best fit only)](2-fit/example1.zip): 

+ There is only 1 input lineshape dataset `A10_x_wx-NmrLine` (simulated with the 2-state simulation GUI and default parameters). 
+ Other files are outputs from fitting this dataset with the 2-state fitting GUI and default paraemters: automatic lorenzian line fit results for the first and last line to estimate the frequency (w0) and line width (dw) of the resonance for the free (P) and bound (PL) species; plot for the fitted lines vs. the input raw data poins of all lines; fitted parameters (K_D and k_off); fitting statistics (R^2 and sum of squares).
+ The optimization algorithm only runs once to search the best-fit parameters satisfying the input dataset. **No** Monte Carlo resamplings and re-fit runs to determine the 95% CI of fitted parameters.

2. [single dataset with Monte Carlo](2-fit/example2.zip):

+ Input dataset and most of the output files are the same as Example 1.
+ Only difference is that the "Monte Carlo" option was selected in the GUI so input data were automatically resampled and re-fit for at least 50 times to determine the 95% CI of fitted parameters.
+ The low and high boundries of the determined 95% CI are reported together with the best-fit values for each fitted parameter. You can report the 95% CI as X +- Y: X is the mean of the fitted low and high boundries; Y is the half width of the interval. 

3. [single dataset and fitting line frequency/width](2-fit/example3.zip):
+ Input dataset and most of the output files are the same as Example 1.
+ Only difference is: if you suspect that the automatic lorenzian line fit for last line (and/or the first line) didn't get the correct frequency (w0) and line width (dw) of the resonance for the bound PL species (and/or the free P species), you can specify these values by creating a text file `PL.txt` (and/or `P.txt`) in the correspoinding dataset folder (e.g. `A10_x_wx-NmrLine` here). 
+ This example dataset contains a `PL.txt` in the dataset folder `A10_x_wx-NmrLine`. The `PL.txt` contains two lines: first line is `400 600` and second line is `90 110`. This is to tell the fitting programe to search the optimal frequency between 400 and 600 s<sup>-1</sup> and optimal line width between 90 and 110 s<sup>-1</sup> for the `PL` state of this `A10_x_wx-NmrLine` resonance, instead of using the estimated values from the automatic lorenzian line fit. If the two values in the first/last line are the same, it's to tell the programe to fix the frequency/width at the specified value instead of searching it.
+ The best frequency/width values are reported in the same `fitted-parameters.txt` along with other fitted thermodynamic or kinetic parameters.
+ You can fit line frequency/width for only any dataset if you have multiple datasets. Just put the line frequency/width file for the corresponding species in the corresponding dataset folder.

4. [multiple datasets and global fitting](2-fit/example4.zip):
+ This example differs from Example 1 by having another input lineshape dataset `D22_x_wx-NmrLine`.
+ The two input lineshape datasets (`A10_x_wx-NmrLine` and `D22_x_wx-NmrLine`, each for a resonance) have the same experimental conditions and thermodynamic/kinetic parameters but different frequency/width, i.e. they are different resonances observed for the same molecule in the same experiment.
+ The programe performes automatic lorenzian line fit (or read the line frequency/width file if found) for each dataset seperately and fit the thermodynamic/kinetic parameters globally.
+ The fitted parameters for each dataset, both the shared thermodynamic/kinetic parameters and the resonance-specific frequency/width parameters (if any), are reported in the same `fitted-parameters.txt`.
+ You can have any number of lineshape datasets in the input data folder (slow fitting if too many) and global fitting will be automatically performed using all of them.

After going through the examples above, please feel free to use any combinations of the demonstrated options to fit your data: single dataset (individual fitting) or multiple datasets (global fitting), best fit only (the default) or Monte Carlo, automatic lorenzian line fit (the default) or fitting line frequency/width of any species for any resonance. It is better to globally fit several datasets with the default options first to have an idea about the data. Then remove noisy datasets and try the good ones again with fitting line frequency/width if necessary to improve the results.

## More examples

For more examples, please refer to our publication:

> C Feng, EL Kovrigin and CB Post (2019). NmrLineGuru: Standalone and User-Friendly GUIs for Fast 1D NMR Lineshape Simulation and Analysis of Multi-State Equilibrium Binding Models. Submitted to Scientific Reports.
