# EventImpact


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**annotation_id** | **str** |  | 
**title** | **str** |  | 
**category** | **str** |  | 
**event_at** | **str** |  | 
**scope_type** | **str** |  | 
**scope_value** | **str** |  | 
**before** | [**EventWindow**](EventWindow.md) |  | 
**after** | [**EventWindow**](EventWindow.md) |  | 
**control_before** | [**EventWindow**](EventWindow.md) |  | 
**control_after** | [**EventWindow**](EventWindow.md) |  | 
**click_change** | **float** |  | [optional] 
**adjusted_click_change** | **float** |  | [optional] 
**complete** | **bool** |  | 

## Example

```python
from flowhunt.models.event_impact import EventImpact

# TODO update the JSON string below
json = "{}"
# create an instance of EventImpact from a JSON string
event_impact_instance = EventImpact.from_json(json)
# print the JSON string representation of the object
print(EventImpact.to_json())

# convert the object into a dict
event_impact_dict = event_impact_instance.to_dict()
# create an instance of EventImpact from a dict
event_impact_from_dict = EventImpact.from_dict(event_impact_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


