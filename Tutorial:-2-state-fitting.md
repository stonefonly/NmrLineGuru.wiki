The interface of the **`2-state fitting`** GUI looks like this:

![](2-fit/2-fit-interface.png)

The GUI is pretty self-explanatory. It shows the model, model assumptions, and example input parameters. You can use the default parameters or change them as you want.

## General concept of fitting

The lineshape fitting procedure is the inverse of simulation. In simulation, you provide values for all parameters to predict the experimental lineshape. In fitting, you have the observed lineshape data and search the values of unknown parameters to best agree with the lineshape data. The unknown parameters are usually the thermodynamic and kinetic constants of the assumed binding model.

## Notes for the input fields and options

**Options for input datasets - Select Folder**: this is where the experimental or simulated lineshape datasets locate. For example: `C:\data` on Windows or `/home/chao/data` on Linux. Click the `Select Folder` button to choose the folder or just copy-paste the path directly into the text box.

**Experimental conditions of the datasets** is similar to those options in the simulation GUIs. The total P or total L concentrations could be a single number (e.g. `300 uM` as shown for total P) if same for all titration points, or a full list (e.g. `0 100 200 300 600 900` as shown for total L) if different for all titration points.

**Model parameters to fit or fix**: These are the unknown thermodynamic and kinetic constants of the assumed binding model. These parameters will be searched in a range to find the best value consistent with the input lineshape datasets. To fit them, please specify the initial guess (initial), minimal possible value (min), and maximal possibl evalue (max) for the searching algorithm. If the parameter value is already known, click `Fix it` and input the known value. Reducing the number of fitting parameters and narrowing the search ranges will help the searching algorithm to converge better/faster.

**Correction factors to fit or fix (optional)**: These are optional parameters to correct experimental uncertainty or noise. 

+ **L_coefficient**: correction factor for uncertain ligand concentrations. If you are not sure about the ligand stock  concentrations and thus the total L concentrations input above, you can choose to fit this correction factor. So the true total L concentrations will be your input values multiplying this correction factor. If the fitted value is substantially different from 1, it means your measured concentrations are indeed not accurate.

+ **baseline_offset**: correction factor for noisy baseline of the lineshape data. If your experimental lineshape data is noisy and the baseline is substantially deviate from 0, you can choose to fit this correction factor. So the searching algorithm will shift input lineshapes up or down to better align with the predicted lineshapes when searching the best-fit values for unknown parameters. If the fitted value is substantially different from 0, it means the baseline of your experimental lineshape data is indeed off from 0.

**Fitting options**:

+ **which fitting olgorithm to use**: By default, we recommand the fast Newton algorithms with bounds, `Newton-active-set` or `Newton-interior-point`. However, these algorithms tend to stuck in local minima so may need to try different initial values. `simplex` is also a local-searching algorithm which may work better sometimes than the Newton algorithms, but it will *ignore the boundries* of fitting paraemters (i.e. those `min` and `max` values specified above) and can get unrealistic values. `GlobalSearch`, `MultiStart`, and `DirectSearch` are global-searching algorithms which find global minimium better but can be very slow. For details of each algorithm, please refer to online manuals of MATLAB. For trying different algorithms, please follow the order in which they are listed.

+ **Use Monte Carlo to generate the 95% condidence intervals of fitting parameters**: If selected, the input spectral slice data will be resampled by adding random noisy and re-fit for at least 50 times to determine the 95% condidence intervals of fitting parameters. The noise level is based on either the specified "Standard Deviation of Noise" for simulated datasets or the actural spectral noise for experimental datasets. Note that Monte Carlo can only determine fitting errors. To determine experimental errors, multiple experiments should be performed and processed independently. The variance from experimental errors is generally larger than that from fitting errors. If multiple experimental datasets are available, results from their independent best-fittings should be used to determine uncertainty for the fitted parameters.

**Output parameters**: select output formats (PNG, EPS, FIG and TXT) and location. Default output formats are PNG, EPS, and TXT. 

## Example input data and fitted results

The folloiwng links point to zipped `Data` folders containing both example input lineshape datasets and output fitted results. Download and unzip to see how they look like.

1. [single dataset and best fit](2-fit/example1): 

2. single dataset w/z Monte Carlo

3. 