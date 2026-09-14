Welcome to the grid-stress wiki!

# Project Description
* We use data for installed **power plants**, their **power generation** & Germany's power consumption across grid levels to predict the power Germany needs in it's grid for 1 Day ahead.
* We can use our model in tandem with a time-series analysis to spot days with a high risk of intervention measures by the grid operators (=TSOs) to keep the grid alive & stable.
* Since we have public comparison values for "predicted power generation (wind / solar)" and "predicted power consumption" for Germany we can use this to validate our own model.

## Scope simplifications:
* Power generation features are limited to only **Wind + Solar** (we have public forecast data for those only)
* European black boxes: we will treat all powerlines to neighboring countries as **two nodes combining all** the other grids:
[`Power Import`] ↔︎ [`Germany`] ↔︎ [`Power Export`]
* We treat the grid as if there was **only 1 voltage level** instead of 7 ([more on voltage network levels](https://www.smard.de/page/en/wiki-article/5884/214026/network-levels))

## Target variable:

`Residual Load` = `Grid Load` - `Wind` - `Solar`

- Residual Load is monitored by gird operators
- Extremes are our **risk cases**:
   - high residual load (imports, tight margins)
   - low/negative residual load (renewable oversupply, negative prices, downward redispatch)

### MVP:
- given today’s data at 12:00
- what will tomorrow's `residual load` curve look like?
- does it show an extreme case?
→ **predict residual load**


### Baseline:
- we already have a [pre-modeled forecast](https://www.smard.de/page/home/marktdaten/78/?marketDataAttributes=%7B%22resolution%22:%22hour%22,%22from%22:1788472800000,%22to%22:1789423199999,%22subcategoryIds%22:%5B1,2,6,5%5D,%22moduleIds%22:%5B1004066,1001226,1001225,1004067,1004068,1001228,1001223,1004069,1004071,1004070,1001227,5000410,6000411,2005097%5D,%22activeChart%22:true,%22style%22:%22color%22,%22categoriesModuleOrder%22:%7B%7D,%22region%22:%22DE%22,%22selectedCategory%22:1%7D) with weather data (TSO generation forecast on wind + solar 🌬️🌞)
→ can we beat the official day-ahead-forecast (Baseline)?

***

# Business Problem
## Target Audience
Our target audience = **German Grid Operators**. They make sure that we have power 24/7 and keep the powergrid stable.

German electrical grid **T**ransmission **S**ystem **O**perators (`TSOs`) have to commit to a future powergrid state (~12 - 36h ahead of time).

## What can happen?
- Future conditions are different from 12 - 36h prediction
- `Residual load` hits extremes (**low / high**) 


## Tasks of TSOs and what is the problem with this?
- activating **reserves**
- shutting down **renewables**
- ordering redispatch ([What is redispatch?](https://www.klafka-hinz.de/wp-content/uploads/Redispatch_2.0_grafik.png))

= 💸💸💸 **Billions** € / year


## What can help?
- better `day-ahead-visibility` (to prepare reserves)
- identify `high-risk-days`
- **schedule maintenance** away from risk days


## What does our project deliver to address this problem?
>[!Tip]
>Grid Stress Early Warning System

### Regression (Residual Load tomorrow):
- Day-Ahead-Forecast in 15-Minute (1 Day = 96 horizons) or 1 hour Intervals 
- Lags + Calendar Features
- Metrics: `MAE` / `RMSE` vs Baseline


### Classification (Do we have a problem tomorrow?):
- Day-Ahead Grid-Stress `flag` (high stress / low stress)
- Example: high stress day => tomorrow's max residual load > 90th-percentile of previous year

### Cost about forecast value (from Regression):
- Avoided cost [€ / MWh] = `Delta-MAE-Regression` (our model vs. Baseline) x mean(`reBAP`) ([what is reBAP](https://www.netztransparenz.de/en/Balancing-Capacity/Imbalance-price/Uniform-imbalance-price-reBAP))
- Even if we can’t beat the baseline annual average we can look for periods when we do (holidays, low-load-days, days when data science students are running GridSearchCV)

***

# Tech Stack