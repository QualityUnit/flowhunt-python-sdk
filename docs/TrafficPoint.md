# TrafficPoint


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**time** | **str** |  | 
**clicks** | **float** |  | 
**impressions** | **float** |  | 
**provisional** | **bool** |  | 

## Example

```python
from flowhunt.models.traffic_point import TrafficPoint

# TODO update the JSON string below
json = "{}"
# create an instance of TrafficPoint from a JSON string
traffic_point_instance = TrafficPoint.from_json(json)
# print the JSON string representation of the object
print(TrafficPoint.to_json())

# convert the object into a dict
traffic_point_dict = traffic_point_instance.to_dict()
# create an instance of TrafficPoint from a dict
traffic_point_from_dict = TrafficPoint.from_dict(traffic_point_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


