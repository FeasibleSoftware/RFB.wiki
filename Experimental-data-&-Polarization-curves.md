# 1. Experimental data format.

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



