Work in progress.

Vanadium Redox Flow Battery[(Wiki)](https://en.wikipedia.org/wiki/Vanadium_redox_battery) is the type of battery currently implemented in the package.

# 1. Initialization
Currently battery objects are stored in .xlsx files (see below). You need to use BatteryDataXLSX() object to initialize battery object. There are three types different models for batteries implemented VanadiumBattery, VanadiumBattery_water, VanadiumBattery_T. The first one models Vanadium battery with membrane crossover, second - also adds water transfer and the third one accounts for thermal effects. Third battery has differences in structure (3 additional parameters), which you can see below.
```
from pathlib import Path
import RFB

# The simplest way to create battery object
path = Path.cwd() / 'Battery.xlsx'
load = RFB.BatteryDataXLSX(path)
battery = RFB.VanadiumBattery(load)

# For battery model with water transfer
path = Path.cwd() / 'Battery.xlsx'
load = RFB.BatteryDataXLSX(path)
battery = RFB.VanadiumBattery_water(load)

# For non-isothermal battery use the following
path = Path.cwd() / 'Battery_T.xlsx'
load = RFB.BatteryDataXLSX(path)
battery = RFB.VanadiumBattery_T(load)
```

It is also important to initialize VoltageModel to be able to calculate battery power output.
You can find theoretical information [here](https://drive.google.com/drive/u/0/folders/1aTyzwxvd5OKPrIecrmxoCd3Mx5_QOVwN).
You can fit the parameters using experimental data, see [here](https://github.com/FeasibleSoftware/RFB/wiki/Experimental-data-&-Polarization-curves).

Or you can use the following values for some quick estimations x=[0.045, 0.4, 2.3*10**(-3)].

## Battery object initialization

```
from pathlib import Path
import RFB

path = Path.cwd() / 'Battery.xlsx'
load = RFB.BatteryDataXLSX(path)
battery = RFB.VanadiumBattery(load, x=[0.045, 0.4, 2.3*10**(-3)])
```

You can find more information on the use of Battery objects [here](https://github.com/FeasibleSoftware/RFB/wiki/Battery-Dynamics).
You can find detailed information on Dynamical Models implementation in the file Dynamical Models.docx in the main [repo](https://github.com/SoulDancer27/RFB-modeling).

# 2. Battery physical model.
You can read more about Vanadium Battery model in [this](https://drive.google.com/file/d/1f_IhPYJetKKrhdZsAJ1-x1Syqnl7gaov/view?usp=sharing) article.

You can find description on battery structure and usage examples below.

# 3. Battery structure.
The following battery structure is implemented.

<img src="https://github.com/FeasibleSoftware/RFB/blob/master/Resources/Battery%20structure.png" alt="Sorry something went wrong" width="600"></img>

Battery objects are currently stored in .xlsx files. You can find example [here](https://drive.google.com/file/d/1FuBagcZRlU2SSwAqRiYZGLaXQKwuUVPf/view?usp=sharing). Or in the repository file Battery.xlsx. Below is the example of Battery.xlsx file with parameter descriptions.

<img src="https://github.com/FeasibleSoftware/RFB/blob/master/Resources/Battery_xlsx.png" alt="Sorry something went wrong" width="600"></img>

## Electrode

| Parameter        | Description          
| :------------- |:-------------|
| L |cell size parallel to electrolyte flow |
| h | cell size orthogonal to electrolyte flow and parallel to membrane|
| w | cell size orthogonal to electrolyte flow and orthogonal to membrane|
| A_ed | electrode surface area, in the example is equal to L*h, but might differ|

## Cell

| Parameter        | Description          
| :------------- |:-------------|
| V | Cell volume|
| C_V2 | V(2+) ions concentration in the negative half-cell|
| C_V3 | V(3+) ions concentration in the negative half-cell|
| C_V4 | V(4+) ions concentration in the positive half-cell|
| C_V5 | V(5+) ions concentration in the positive half-cell|
| T ***| Cell temperature |

*** - For non-isothermal battery model.

## Tank

| Parameter        | Description          
| :------------- |:-------------|
| V | Tank volume|
| C_V2 | V(2+) ions concentration in the negative electrolyte tank|
| C_V3 | V(3+) ions concentration in the negative electrolyte tank|
| C_V4 | V(4+) ions concentration in the positive electrolyte tank|
| C_V5 | V(5+) ions concentration in the positive electrolyte tank|
| T ***| Tank temperature |

*** - For non-isothermal battery model.

## Membrane

| Parameter        | Description          
| :------------- |:-------------|
| K2, K3 | Partitioning coefficients for V(2+), V(3+) K(i)=C_Vi(membrane)/C_Vi(cell)|
| K4, K5| Partitioning coefficients for V(4+), V(5+) K(i)=C_Vi(membrane)/C_Vi(cell)|
| D2, D3, D4, D5| Membrane diffusion coefficients|
| lambda | water content coefficient * |
| ksi | water electro-osmotic coefficient *|
| conductivity | membrane conductivity coefficient *|
| porosity | membrane permeability coefficient *|
| dm | membrane width|

* Look [here](https://drive.google.com/file/d/1f_IhPYJetKKrhdZsAJ1-x1Syqnl7gaov/view?usp=sharing) for more information.

## Stack

| Parameter        | Description          
| :------------- |:-------------|
| Ncells | number of cells in a stack |

## Load

| Parameter        | Description          
| :------------- |:-------------|
| I | Electrical current |

## Electrolyte

| Parameter        | Description          
| :------------- |:-------------|
| C_b | Maximal initial vanadium concentration *|
| C_H | H(+) ions concentration |
| Cf | fixed sites molar concentration *|
| Val_V2| Valence of V(2+) ion|
| Val_V3| Valence of V(3+) ion|
| Val_V4| Valence of V(4+) ion|
| Val_V5| Valence of V(5+) ion|
| density ***| Electrolyte density |
| Cp ***| Electrolyte heat capacity |

* Look [here](https://drive.google.com/file/d/1f_IhPYJetKKrhdZsAJ1-x1Syqnl7gaov/view?usp=sharing) for more information.
*** For non-isothermal battery model.

## Hydraulics

| Parameter        | Description          
| :------------- |:-------------|
| Q | Electrolyte flow through the half-cell|
| A_channel| Surface area of the cell orthogonal to electrolyte flow|
