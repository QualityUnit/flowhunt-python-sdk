# AnomalyPoint


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**time** | **str** |  | 
**clicks** | **float** |  | 
**impressions** | **float** |  | 
**expected_clicks** | **float** |  | [optional] 
**expected_impressions** | **float** |  | [optional] 
**orders** | **float** |  | [optional] 
**expected_orders** | **float** |  | [optional] 
**provisional** | **bool** |  | 
**kind** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.anomaly_point import AnomalyPoint

# TODO update the JSON string below
json = "{}"
# create an instance of AnomalyPoint from a JSON string
anomaly_point_instance = AnomalyPoint.from_json(json)
# print the JSON string representation of the object
print(AnomalyPoint.to_json())

# convert the object into a dict
anomaly_point_dict = anomaly_point_instance.to_dict()
# create an instance of AnomalyPoint from a dict
anomaly_point_from_dict = AnomalyPoint.from_dict(anomaly_point_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


