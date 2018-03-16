_P1: Description of how the Holt Winters model works and what it will output._

## Required Parameters:
* **Series**
* **Number of Predictions**
* **Number of Training Weeks**
* **Stride Length**
* **Alpha**
* **Beta**
* **Gamma**
* **Data_File**

## Source code location:
*Predictor/PModules/HoltWinters/HoltWinters.py*

## Sample code:
_sample code here_

## Methods:
* `set_parameters()`: called by the PFramework to allow the user to update the default parameter values
* `initial_trend()`: internal function used by Holt-Winters to find the average trend across all seasonal values
* `initial_seasonal_components(series, series_length)`: internal function used by Holt-Winters to calculate the initial seasonal values corresponding to each observed season
* `triple_exponential_smoothing(series, slen, alpha, beta, gamma, n_preds)`: internal function used to implement the entire Holt-Winters algorithm
* `call_model()`: called by the PFramework to initiate the generation of data using the Holt-Winters algorithm