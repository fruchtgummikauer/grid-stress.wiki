Welcome to the grid-stress wiki!

# Project Description
* We use data for installed **power plants**, their **power generation** & Germany's power consumption across grid levels to predict the power Germany needs in it's grid for 1 Day ahead.
* We can use our model in tandem with a time-series analysis to spot days with a high risk of intervention measures by the grid operators (=TSOs) to keep the grid alive & stable.
* Since we have public comparison values for "predicted power generation (wind / solar)" and "predicted power consumption" for Germany we can use this to validate our own model.

## Scope simplifications:
* Power generation features are limited to only **Wind + Solar** (we have public forecast data for those only)
* European black boxes: we will treat all powerlines to neighboring countries as **two nodes combining all** the other grids:
[`Power Import`] ↔︎ [`Germany`] ↔︎ [`Power Export`]
* We treat the grid as if there was **only 1 voltage level** instead of 7 [more on voltage network levels](https://www.smard.de/page/en/wiki-article/5884/214026/network-levels)


# Business Problem
## Target Audience
Our target audience = **German Grid Operators**. They make sure that we have power 24/7 and keep the powergrid stable.

German electrical grid **T**ransmission **S**ystem **O**perators (`TSOs`) have to commit to a future powergrid state (~12 - 36h ahead of time).

## What can happen?
- Future conditions are different from 12 - 36h prediction
- `Residual load` hits extremes (**low / high**)


## Tasks of TSOs and what is the problem with this?
- activating reserves
- shutting down renewables
- ordering re-dispatch (What is re-dispatch?)

# Tech Stack