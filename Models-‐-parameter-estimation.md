## Introduction

Once we have selected the Hanazaki model as the reservoir routine to be included in LISFLOOD, the challenge is how to estimate the model parameters for all the reservoirs in EFAS or GloFAS.

The final implementation of the Hanazaki model in LISFLOOD uses 2 reservoir parameters:

* $\alpha$ is the fraction of the total storage that defines the flood limit. Hanazaki estimates this value as the percentile 75 of the observed timeseries of storage. As we will not have storage observation for the majority of the reservoirs, we need to find a way to estimate this parameter.
* $\delta$ is the factor of the 100-year return discharge that defines the flood outflow. Hanazaki assumes a constant value of 0.30. The 100-year discharge can be calculated from the EFAS or GloFAS long-term run, and we will look for parameter values that optimize the model performance.

In the figure below, $\alpha$ tunes the value of $V_f$ and $\delta$ the value of $Q_f$. Indirectly, $V_f$ affects the conservative limit ($V_c=0.5 \cdot V_f$) and the emergency limit ($$V_e=V_f+0.8\cdot\left(V_{tot}-V_f\right)$$).

![image](https://github.com/user-attachments/assets/83340f9c-41a1-48cc-b789-edaa245f172b)
***Figure 1**. Scheme of the Hanazaki reservoir routine.*

## Data

The dataset includes reservoirs in the US (123), Mexico (59), Brazil (48) and Spain (130) included in the GRanD (Global Reservoirs and Dams) dataset and for which observed timeseries are available.

![image](./images/models-pest/regulation_maps.jpg)

***Figure 2**.Geographic distribution of reservoirs. The size of the dots represents the storage capacity and the colours the two regulation indices.*

### Attributes

The explanatory variables are taken either from GRanD or from the GloFAS/EFAS meteorological forcings. The idea is that these variables should be available for any reservoir in GloFAS or EFAS. Highly correlated variables were removed in most cases; for instance, latitude or elevation are highly correlated with the climatic indices and were removed.

***Table 1**. Attributes used in the parameter estimator model.*

| **Group** | **Acronym** | **Description** | **Source** |
| --------- | ------------ | --------------- | ---------- | 
| Climatic indices | *temp_mean* | Average temperature (C) | (Glo/E)FAS meteorology |
|           | *pet_mean* | Average potential evapotranspiration (mm) | (Glo/E)FAS meteorology |
|           | *precip_mean* | Average precipitation (mm) | (Glo/E)FAS meteorology |
|           | *snow_mean* | Average snowfall (mm) | (Glo/E)FAS meteorology |
|           | *aridity* | Ratio between precipitation and potential evapotranspiration | (Glo/E)FAS meteorology |
|           | *seasonality* | Relative difference between the rainiest and driest month | (Glo/E)FAS meteorology |
|           | *high_precip_freq* | Proportion of days with precipitation over 20 mm | (Glo/E)FAS meteorology |
|           | *high_precip_dur* | Average duration of events over 20 mm/day | (Glo/E)FAS meteorology |
|           | *low_precip_freq* | Proportion of days with precipitation below 1 mm | (Glo/E)FAS meteorology |
|           | *low_precip_dur* | Average duration of dry spells | (Glo/E)FAS meteorology |
| reservoir/dam characteristics | *cap_mcm* | Reservoir storage capacity (hm3) | GRanD |
|           | *dam_hgt_m* | Dam height (m) | GRanD |
|           | *dam_len_m* | Dam length (m) | GRanD |
|           | *depth_m* | Reservoir depth (m) | GRanD |
|           | *dor_y* | Degree of regulation (years) | GRanD |
|           | *dod_m* | Degree of disruptivity (m) | GRanD |
| water usage | *hydropower* |  | GRanD |
|           | *flood* |  | GRanD |
|           | *fish* |  | GRanD |
|           | *irrigation* |  | GRanD |
|           | *navigation* |  | GRanD |
|           | *recreation* |  | GRanD |
|           | *supply* |  | GRanD |

### Reservoir model parameters

The targets in the parameter estimator model ar the reservoir model parameters. The values of these two parameters were calibrated individually using the Shuffle Complex Evolution University of Arizona (SCE-UA) algorithm. The calibration used as input the reservoir inflow: observed in the case of US and Brazil, simulated in GloFAS for Mexico, simulated in EFAS for Spain. The targets of the calibration were the observed reservoir storage and outflow.

![image](./images/models-pest/parameter_maps_bivariate.jpg)

***Figure 3**. Parameter values obtained from the **calibration of storage and outflow**.*

The maps above show the optimised parameter values and the geographic distribution. In many cases, the calibration selected a value in one of the extremes of the search range. In contrast, the maps below show the default parameter values according to the definition by Hanazaki. The $\delta$ parameter is constant (0.3), but the $\alpha$ parameter shows  a clear geographical pattern.

![image](./images/models-pest/parameter_maps_default.jpg)

***Figure 4**. **Default** parameter values according to Hanazaki's definition.*

Reservoirs whose performance was poor (KGE below 0.25) in either storage or outflow simulation were discarded and were not used to train the parameter estimator. The maps below show the performance in terms of storage (left) and outflow (right) obtained after calibration. There are several reservoirs in Southeast US with poor storage simulation.

![image](./images/models-pest/performance_maps_bivariate.jpg)

***Figure 5**. Storage and outflow performance (in terms of KGE) of the calibrated parameters.*

### Time series

The inflow, storage and outflow time series used in the calibration of the reservoir model parameters were used to run the Hanazaki model with the estimated parameters (inflow time series), and to assess the performance (storage and outflow time series).

## Methods

### Parameter estimation

#### Benchmark

#### Random forest 1

#### Random forest 2

#### Gradient boosted regression trees

In progress.

## Results

### Parameter values



### Attribute importance

### Hydrological performance

## Conclusion

