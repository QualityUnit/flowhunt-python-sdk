# PaidPoint


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**time** | **str** |  | 
**organic_clicks** | **float** |  | 
**organic_impressions** | **float** |  | 
**paid_clicks** | **float** |  | 
**paid_impressions** | **float** |  | 
**paid_spend** | **float** |  | 
**provisional** | **bool** |  | 

## Example

```python
from flowhunt.models.paid_point import PaidPoint

# TODO update the JSON string below
json = "{}"
# create an instance of PaidPoint from a JSON string
paid_point_instance = PaidPoint.from_json(json)
# print the JSON string representation of the object
print(PaidPoint.to_json())

# convert the object into a dict
paid_point_dict = paid_point_instance.to_dict()
# create an instance of PaidPoint from a dict
paid_point_from_dict = PaidPoint.from_dict(paid_point_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


