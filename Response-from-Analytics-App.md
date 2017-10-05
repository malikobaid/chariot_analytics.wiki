# Analytics App Response 

## API Calls

### GET /api/all_deployments
Returns a json object containing hourly predictions for all deployments

Example:
Assuming there are three deployments on the chariot server, the top level of the returned json will have three deployment prediction objects [0 1 2] one for each deployment as shown below:

![All Deployments](https://github.com/malikobaid/chariot_analytics/blob/master/wiki/Images/all_deployments.png)

Each deployment contains predictions for multiple what if scenarios (configurable by changing the [[analytics_config.py|https://github.com/malikobaid/chariot_analytics/wiki/Analytics-Configuration-File]] file), e.g. if set point temperature is changed by +-2 [2,1,0,-1,2] and external temperature changes by +-2 [2,1,0,-1,2] i.e. (25 in total). 
![Prediction Details](https://github.com/malikobaid/chariot_analytics/blob/master/wiki/Images/deployment_prediction_details_txt.png)

Each what if prediction contains 1) The hourly cost predictions and 2) The what if conditions based on which the predictions are made.
![What if Details](https://github.com/malikobaid/chariot_analytics/blob/master/wiki/Images/Each_whatif_prediction.png)

## Errors
In case of an error e.g. if data for a deployment is not available the output json for that particular deployment will only contain the deployment id and an error message as shown below.
![Deployment_Error](https://github.com/malikobaid/chariot_analytics/blob/master/wiki/Images/Deployment_Error.png)

A Complete (dummy) json output can be downloaded from  [[here|https://github.com/malikobaid/chariot_analytics/blob/master/wiki/Images/dummy_preditions.json]]
***


