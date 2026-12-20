# AnomalyIncident


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**kind** | **str** |  | 
**start** | **str** |  | 
**end** | **str** |  | 
**hours** | **int** |  | 
**clicks** | **float** |  | 
**expected_clicks** | **float** |  | 
**impressions** | **float** |  | 
**expected_impressions** | **float** |  | 
**orders** | **float** |  | [optional] 
**expected_orders** | **float** |  | [optional] 
**click_change** | **float** |  | 
**revenue_change** | **float** |  | [optional] 

## Example

```python
from flowhunt.models.anomaly_incident import AnomalyIncident

# TODO update the JSON string below
json = "{}"
# create an instance of AnomalyIncident from a JSON string
anomaly_incident_instance = AnomalyIncident.from_json(json)
# print the JSON string representation of the object
print(AnomalyIncident.to_json())

# convert the object into a dict
anomaly_incident_dict = anomaly_incident_instance.to_dict()
# create an instance of AnomalyIncident from a dict
anomaly_incident_from_dict = AnomalyIncident.from_dict(anomaly_incident_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


