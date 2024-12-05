## Introduction

Once we have selected the Hanazaki model as the reservoir routine to be included in LISFLOOD, the challenge is how to estimate the model parameters for all the reservoirs in EFAS or GloFAS.

The final implementation of the Hanazaki model in LISFLOOD uses 2 reservoir parameters:

* $\alpha$ is the fraction of the total storage that defines the flood limit. Hanazaki estimates this value as the percentile 75 of the observed timeseries of storage. As we will not have storage observation for the majority of the reservoirs, we need to find a way to estimate this parameter.
* $\delta$ is the factor of the 100-year return discharge that defines the flood outflow. Hanazaki assumes a constant value of 0.30. The 100-year discharge can be calculated from the EFAS or GloFAS long-term run, and we will look for parameter values that optimize the model performance.

In the figure below, $\alpha$ tunes the value of $V_f$ and $\delta$ the value of $Q_f$. Indirectly, $V_f$ affects the conservative limit ($V_c=0.5 \cdot V_f$) and the emergency limit ($V_e=V_f+0.8\cdot\left(V_{tot}-V_f\right)$).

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

### Benchmark

As reference, we will use the performance of the default and calibration parameters presented above. The default parameters cannot be used in EFAS6 or GloFAS5 because the definition of the $\alpha$ parameter requires time series of observed storage, which are not available for many reservoirs. 

### Parameter estimation

I have tested three different parameter estimator models:

* A random forest regressor specific to each of the parameters, referred to as *random forest 1*.
* A random forest regressor that estimates both parameters at once, referred to as *random forest 2*.
* A gradient boosted regression tree model that estimates both parameters at once. This work is still in progress.

The 211 reservoirs with good enough performance in the calibration were divided in two samples: 70% were used for training and the remaining 30% for testing. Training consists in finding the most appropriate hyperparameters in the model. The grid search function in `scikit-learn` was used to find the hyperparameters, applying 5-fold cross validation and using the mean squared error as the objective function.

## Results

### Parameter values

The scatter plots below compared the parameters estimated with the two different random forest models with those that were the target in the training, i.e., the calibrated parameters. Blue dots represent reservoirs in the training set and orange dots those in the test set.

<img src='./images/models-pest/parameter_scatter.jpg' width='800'>

***Figure 6**. Comparison of the parameter values obtained in the calibration, the estimation specific to each parameter (random forest 1), and the estimation of both parameters at once (random forest 2).*

If the parameter estimator would perform well, the dots in the top row should align with the diagonal. That is not the case in neither of the parameters. It is interesting that the calibration selected parameter values that extend through all the parameter range, and in many caes are in one of the extremes, but both random fores models estimate values within a narrower range, particularly for $\delta$.

The bottom row compares the two random forest approahces. The estimated values of $\alpha$ are practically identical, whereas there is some scatter in the estimated values of $\delta$. Overall, it seems like theres is no gain in training two models instead of just one.

### Attribute importance

The random forest model allows us to inspect the importance of the explanatory variables. The bar plots below show the results for the parameter-specific model (*random forest 1*) and the single model (*random forest 2*).

<img src='./images/models-pest/importance_bar_rf1.jpg' width='800'>

***Figure 7**. Importance of the explanatory variables in the parameter-specific random forest.*

<img src='./images/models-pest/importance_bar_rf2.jpg' width='450'>

***Figure 8**. Importance of the explanatory variables in the random forest that estimates both parameters simultaneously.*

The importance of the variables is very similar in the random forest that only estimates $\alpha$ (left panel in Figure 7) and in the random forest that estimates both parameters (Figure 8). The most important variables are the storage capacity, the average temperature and the degree of regulation, which seem plausible. It is remarkable that the water use variables do not seem important, except for the flood control in the model that estimates $\delta$ (right panel in Figure 7). The water use is included as boolean values and this might be limiting the ability of the model to extract valuable information.

### Hydrological performance

The Hanazaki routine was run with the estimated parameter values. The scatter plots below compare the performance of the routine using default, calibrated or estimated parameters. The left column shows performance in terms of storage simulation, and the right column in terms of outflow.

<img src='./images/models-pest/performance_scatter.jpg' width='800'>

***Figure 9**. Importance of the explanatory variables in the parameter-specific random forest.*

The outflow performance is very insensitive to the parameter values. Except for a few cases in the bivariate calibration (right, central panel), where the performance is slightly better, the default and estimated parameters (with both random forest models) perform practically identical. I have checked the iterations in the SCE-UA calibration of the US reservoirs and the same conclusion emerges: in many reservoirs there was only sensitivity in the storage simulation. As an example, the figure below shows the evolution in performance during the three calibrations performed for reseservoir with GRanD ID 355 (US). Blue dots represent iterations in the calibration of storage, orange the calibration of outflow, and green the calibration of both storage and outflow. The outflow performance is very insentive to both the values of $\alpha$ and $\delta$.

<img src='./images/models-pest/SCEUA_calibration_355.jpg' width='800'>

***Figure 10**. Sensitivity of the model parameters in the calibration of storage, outflow or both for the reservoir with GRanD ID 355.*

Coming back to Figure 9, the performance in terms of storage does change depending on the parameter values. Obviusly, the best values are obtained when calibrating the parameter of each reservoir. The question is whether the default or the estimated parameter perform better (top, left panel). In the majority of reservoirs the two approaches perform similar, but there seem to be more reservoirs where the performance is improved when using the random forest estimator than reservoirs where the performance was worsened.

## Conclusion

This document explains a test to train a random forest that estimates the two model parameters of the Hanazaki reservoir routine. The model was trained to estimate parameter values obtained from the calibration of observed time series of storage and outflow. Reservoir characteristics taken from GRanD and climatic indices from EFAS/GloFAS meteorological inputs were used as the explanatory variables.

The preliminary results show that the random forest cannot replicate the parameter values of the calibration. A quick test using gradient boosted regression trees —a model somehow similar to random forest but more powerful— was able to better replicate the calibrated parameter values, but further tuning is required due to overfitting.

The performance of the reservoir routine when using the estimated parameter differs depending on the target variable. Outflow has shown to be an insensitive variable; no matter the parameter values (default, calibrated or estimated), the performance in terms of outflow is mostly identical. However, the simulation of storage does change depending on the parameter values. The estimated parameters perform worse than those obtained from the calibration, and just slightly better than the default parameters.