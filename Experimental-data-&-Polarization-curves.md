# 1. Experimental data format.
[create an anchor](#anchors-in-markdown)
There is a sample of open-source experimental data [here](https://drive.google.com/drive/u/0/folders/1aTyzwxvd5OKPrIecrmxoCd3Mx5_QOVwN).
It is a data set on Polarization curve experiment, which is a well-known method to determine flow cell power characteristics. You can read more about it [here](https://drive.google.com/drive/u/0/folders/1aTyzwxvd5OKPrIecrmxoCd3Mx5_QOVwN).
The data set contains three columns namely 't', 'I', 'U' which are in a standard Matlab .csv export format.

## 1.1 Data parsing
A method for data parsing is implemented that is technically a wrapper around pandas.read_csv() [method](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.read_csv.html). There is a class ExperimentalDataCSV which has 2 methods: loadFile() and loadFolder(). 
```
class ExperimentalDataCSV():

--> __init__():
path - path to the file
header=0 (default) - number of header rows. Use none to read data without headers
sep='\t' (default) - columns separator. Default value is configured for Matlab data export
names=['t', 'U', 'I'] (default) - these column names will be assigned to the dataFrame after parsing
columns=[0, 1, 2] (default) - column indexes to read data from
applymap=parseMatlab() (default) - this method is applied to every value in a dataFrame. By default it is configured to read .csv data exported from Matlab

--> loadFile():
- applies pandas.read_csv() to the file specified in self.path returns pandas.dataFrame object
--> loadFolder():
- applies loadFile() to every .csv or .txt file in a folder specified in self.path. Returns a list of pandas.dataFrame objects
```

Example for Matlab exported .csv file:
```
from pathlib import Path
import RFB

# Opening experimental data
data_path = Path.cwd() / 'Data' / 'Discharge curve' / '10%SOC' / '50rpm.txt'

data = RFB.ExperimentalDataCSV(data_path).loadFile()
```

Example for a folder with .csv fles:
```
from pathlib import Path
import RFB

# Opening experimental data
data_path = Path.cwd() / 'Data' / 'Discharge curve' / '10%SOC' 

data = RFB.ExperimentalDataCSV(data_path).loadFolder()
```

### Note:
You might want more flexibility in reading experimental data. Thats completely fine. You can still use all of the package methods and classes as long as dataFrames contain columns with the names 't', 'I' and 'U'. Package methods for data-processing rely on these column names. There are two methods that use experimental data: plot_IU() and select_meaningful_data(), and one class PolarizationCurve which uses data to fit polarization curve model for the flow cell.

## 1.2 Plotting
There is a method called plot_IU() which takes dataFrame with named columns 't', 'I', 'U' and plots I and U as a functions of time on the same chart with two differently scaled axes.

Example:
```
from pathlib import Path
import RFB

# Opening experimental data
data_path = Path.cwd() / 'Data' / 'Discharge curve' / '10%SOC' / '50rpm.txt'

data = RFB.ExperimentalDataCSV(data_path).loadFile()
RFB.plot_IU(data)
```
<img src='https://github.com/FeasibleSoftware/RFB/blob/master/Resources/IU_serie.png' alt='IU_serie image missing'/>

## 1.3 Selecting data
On the chart above data on polarization curve experiment is presented. You can see that it is a so-called Polarization curve on discharge. Although useful experimental data is mixed with the periods of battery inactivity, as well as, recharge periods. You can learn about it in the articles describing polarization curves in detail. To extract useful experimenta data a method was implemented:
```
select_meaningful_data():
--> data - a dataFrame with named columns 't', 'I', 'U'
--> mode - a string either 'charge' or 'discharge'
--> tolerance - a value of current to separate experimental series (for the dataset included decent value is 50mA)
```
This function uses an assumption of approximately constant current during each experimental serie. It separates series based on the tolerance parameter. And returns a list of dataFrames, 1 for each experiment.

Example:
```
from pathlib import Path
import RFB

# Opening experimental data
data_path = Path.cwd() / 'Data' / 'Discharge curve' / '10%SOC' / '50rpm.txt'

data = RFB.ExperimentalDataCSV(data_path).loadFile()
data = RFB.select_meaningful_data(data, mode='discharge', tolerance=50)
RFB.plot_IU(data[2])
```
<img src='https://github.com/FeasibleSoftware/RFB/blob/master/Resources/IU.png' alt='IU image is missing'/>

# 2. Polarization curve fitting.
Polarization curve is a well-known method to obtain battery power output for various operation modes. In the package three parametrical model is implemented. You can read about model [here](https://drive.google.com/drive/u/0/folders/1aTyzwxvd5OKPrIecrmxoCd3Mx5_QOVwN). In short it allows to calculate battery voltage as a function of electrolyte flow and external load (I) accounting for concentrational and omic losses.

```
class PolarizationCurve:
--> __init__():
battery- Battery object
data- ExperimentalData object
data_type- "raw", "experiment", "summary"

**kwargs:
current_unit - "A" or "mA" if "mA" is selected, current is divided by 1000
mode - "charge" or "discharge"
tolerance - a parameter to select experimental data
metadata - dict with u and C values for each of the experimental series
use_starting_point - bool. If set to True calculates C values from starting point for each experimental curve.
with_dynamical - bool. If set to True C values are recalculated for each point accounting for battery discharge.


--> fit(): uses least squares optimization with constraints to fit model parameters
- returns a vector of parameters values

--> plot(): plots all of the polarization curves (experimental data vs fitted model on the same plot)
```

## 2.1 Use
You need three things to initialize PolarizationCurve object:
1. Experimental data

There are three possible ways to pass experimental data to the class constructor indicated by the parameter data_type
* raw - unprocessed .csv file like in the [sample data](https://drive.google.com/drive/u/0/folders/1aTyzwxvd5OKPrIecrmxoCd3Mx5_QOVwN)
* experiment - a list containing only experimental data (the result of applying select_meaningful_data to a raw dataset)
* summary - a dataFrame of the following structure:
<img src='https://github.com/FeasibleSoftware/RFB/blob/master/Resources/Data_summary.png' alt='Data summary image is missing'/>

A list of «summary» dataFrames is passed to the optimizator. In the simplest case it uses only 'I' and 'U_end' values, although many other options exist(see below).

2. Battery
You need to pass battery object. Due to the fact that battery power output depends on battery structure and parameters.
You can read more about Battery objects [here](https://github.com/FeasibleSoftware/RFB/wiki/Vanadium-Battery/_edit).

3. Additional information.
You need to pass additional parameters to properly set up PolarizationCurve object and fit model parameters.
For each dataSet you need the following values: battery State Of Charge and electrolyte flow rate.

They are stored in a dictionary.
``` 
PolarizationCurve.metadata:
u - a vector of length n where n is a number of experimental series(number of files with data)
C - a matrix of size n*i, where i is the number of ions in the cell (see source code for detailed info)
```
By default all of the C values are determined using starting points of the polarization curve see [here](https://drive.google.com/drive/u/0/folders/1aTyzwxvd5OKPrIecrmxoCd3Mx5_QOVwN). You can unset it by passing use_starting_point = False to the constructor. To set up PolarizationCurve.metadata.u you can use function rpm_to_u() to convert values from ml/min to m/s. See example below.

```
pol_curve = RFB.PolarizationCurve(battery, data, current_unit='mA', use_starting_point = False)
```

### Additional info
You can also account for battery discharge during experiment. If you set with_dynamical flag to true battery dynamical model is solved for each experiment and values for State of Charge are corrected accordingly.

```
pol_curve.with_dynamical = True
```

Code examples:
 
```
# Simple example
from pathlib import Path
import RFB

# Initializing battery object
path = Path.cwd() / 'Battery.xlsx'
load = RFB.BatteryDataXLSX(path)
battery = RFB.VanadiumBattery(load, x=[0.045, 0.4, 2.3*10**(-3)], crossover=False)

# Opening and parsing experimental data
data_path = Path.cwd() / 'Data' / 'Discharge curve' / '10%SOC/'
data = RFB.ExperimentalDataCSV(data_path).loadFolder()

# Initializing polarization curve
pol_curve = RFB.PolarizationCurve(battery, data, current_unit='mA')

# Additional parameters
# Electrolyte flow rate in m/s 
# Converts u from Q set in ml/min
pol_curve.metadata['u'] = [RFB.rpm_to_u(Q, battery.Electrode['A_ed']) for Q in [10, 50, 80]]

# See Additional info above
# pol_curve.with_dynamical = True

# Once all of the values are set you can now fit the parameters and plot the curves
result = pol_curve.fit()
pol_curve.plot()
```
<img src='https://github.com/FeasibleSoftware/RFB/blob/master/Resources/PolCurve.png' alt='Pol_curve image is missing'/>