## This page contains some code examples to get you started.

For the examples on this page to work you need package installed. 
Check [Installation guide](https://github.com/FeasibleSoftware/RFB/wiki/Installation-guide) to learn how to do it.

Also you will need files with Battery parameters and experimental data folder. 
You can find them on [google drive](https://drive.google.com/drive/folders/1aTyzwxvd5OKPrIecrmxoCd3Mx5_QOVwN?usp=sharing).
 
If you chose to clone entire github repository you already have these files. 
Download file Battery.xlsx and Data folder if you used [Simple installation](https://github.com/FeasibleSoftware/RFB/wiki/Installation-guide#22-simple-way).

So, in case of simple installation your project directory should look like this:

![
->Data
->Battery.xlsx
->test.py
](https://github.com/FeasibleSoftware/RFB/blob/master/Resources/DirectoryView.png)

Battery.xlsx contains Vanadium Flow Battery parameters. You can read about it [here](https://github.com/FeasibleSoftware/RFB/wiki/Vanadium-Battery).
And Data folder contains polarization curve [data](https://github.com/FeasibleSoftware/RFB/wiki/Experimental-data-&-Polarization-curves).

## Examples
1. Initializing Battery object.
```
from pathlib import Path
import RFB

path = Path.cwd() / 'Battery.xlsx'
load = RFB.BatteryDataXLSX(path)

battery = RFB.VanadiumBattery(load, x=[0.045, 0.4, 2.3*10**(-3)], crossover=False)
```
2. Fitting Polarization curve.
```
import matplotlib.pyplot as plt
from pathlib import Path
import RFB

path = Path.cwd() / 'Battery.xlsx'
load = RFB.BatteryDataXLSX(path)
battery = RFB.VanadiumBattery(load, x=[0.045, 0.4, 2.3*10**(-3)], crossover=False)

data_path = Path.cwd() / 'Data' / 'Discharge curve' / '10%SOC/'

data = RFB.ExperimentalDataCSV(data_path).loadFolder()

pol_curve = RFB.PolarizationCurve(battery, data, current_unit='mA')

pol_curve.metadata['u'] = [RFB.rpm_to_u(Q, battery.Electrode['A']) for Q in [10, 50, 80]]
# pol_curve.with_dynamical = True

result = pol_curve.fit()
pol_curve.plot()
```
3. Solving Dynamical model.

```
import matplotlib.pyplot as plt
from pathlib import Path
import RFB

path = Path.cwd() / 'Battery.xlsx'
load = RFB.BatteryDataXLSX(path)
battery = RFB.VanadiumBattery(load, x=[0.045, 0.4, 2.3*10**(-3)], crossover=False)

battery.DynamicalModel.constraints.update({'SOC_max': 0.99, 'SOC_min': 0.01, 'U_max': 1.7, 'U_min': 0.8})
battery.DynamicalModel.rect_current_args = {'I_high': 3, 'I_low': -3, 't_high': 2600, 't_low': 2600}
dynamics = battery.Solve(t_end=5200, I='rect')

plt.plot(dynamics['I'])
plt.show()
plt.plot(dynamics['U'])
plt.show()
plt.plot(dynamics['C'])
plt.show()
```

4. Solving ChargeDischarge curve.
```
import matplotlib.pyplot as plt
from pathlib import Path
import RFB

# Creating Battery
path = Path.cwd() / 'Battery.xlsx'
load = RFB.BatteryDataXLSX(path)
battery = RFB.VanadiumBattery(load, x=[0.045, 0.4, 2.3*10**(-3)], crossover=False)

# Solving ChargeDischarge curve
charge = RFB.ChargeDischarge(battery)
charge.set_rect_args(3, -3, 2600, 2600)
charge.set_constraints(0.99, 0.01, 1.7, 0.8)
charge.Solve(t_end=5200)
plt.plot(charge.result['U'])
plt.show()
```
5. Plotting I and U on the same chart.
```
from pathlib import Path
import RFB

# Opening experimental data
data_path = Path.cwd() / 'Data' / 'Discharge curve' / '10%SOC' / '50rpm.txt'

data = RFB.ExperimentalDataCSV(data_path).loadFile()
data = RFB.select_meaningful_data(data, mode='discharge', tolerance=50)
RFB.plot_IU(data[2])
```