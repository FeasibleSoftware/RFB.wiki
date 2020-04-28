Vanadium Redox Flow Battery[(Wiki)](https://en.wikipedia.org/wiki/Vanadium_redox_battery) is the type of battery currently implemented in the package.

# 1. Battery physical model.
You can read more about Vanadium Battery model in [this](https://drive.google.com/file/d/1f_IhPYJetKKrhdZsAJ1-x1Syqnl7gaov/view?usp=sharing) article.

You can find description on battery structure and usage examples below.

# 2. Battery structure.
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

## Tank

| Parameter        | Description          
| :------------- |:-------------|
| V | Tank volume|
| C_V2 | V(2+) ions concentration in the negative electrolyte tank|
| C_V3 | V(3+) ions concentration in the negative electrolyte tank|
| C_V4 | V(4+) ions concentration in the positive electrolyte tank|
| C_V5 | V(5+) ions concentration in the positive electrolyte tank|

## Membrane

| Parameter        | Description          
| :------------- |:-------------|
|||
|||
|||
|||

## Stack

| Parameter        | Description          
| :------------- |:-------------|

## Load

| Parameter        | Description          
| :------------- |:-------------|

## Electrolyte

| Parameter        | Description          
| :------------- |:-------------|

## Hydraulics

| Parameter        | Description          
| :------------- |:-------------|
