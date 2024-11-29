Once we have selected the Hanazaki model as the reservoir routine to be included in LISFLOOD, the challenge is how to estimate the model parameters for all the reservoirs in EFAS or GloFAS.

The final implementation of the Hanazaki model in LISFLOOD uses 2 reservoir parameters:

* $\alpha$ is the fraction of the total storage that defines the flood limit. Hanazaki estimates this value as the percentile 75 of the observed timeseries of storage. As we will not have storage observation for the majority of the reservoirs, we need to find a way to estimate this parameter.
* $\delta$ is the factor of the 100-year return discharge that defines the flood outflow. Hanazaki assumes a constant value of 0.30. The 100-year discharge can be calculated from the EFAS or GloFAS long-term run, and we will look for parameter values that optimize the model performance.



## Data

### Attributes

### Time series

### Reservoir model parameters

## Methods

### Calibration

### Parameter estimation

#### Benchmark

#### Random forest 1

#### Random forest 2

#### Gradient boosted regression trees

## Results

### Parameter values

### Attribute importance

### Hydrological performance

## Conclusion

