# PlannerTargetingEcho

The market a result measures, echoed back exactly as it was queried.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**country** | **str** |  | 
**language** | **str** |  | 
**network** | [**PlannerNetwork**](PlannerNetwork.md) |  | 
**geo_target_id** | **int** |  | 
**language_constant_id** | **int** |  | 

## Example

```python
from flowhunt.models.planner_targeting_echo import PlannerTargetingEcho

# TODO update the JSON string below
json = "{}"
# create an instance of PlannerTargetingEcho from a JSON string
planner_targeting_echo_instance = PlannerTargetingEcho.from_json(json)
# print the JSON string representation of the object
print(PlannerTargetingEcho.to_json())

# convert the object into a dict
planner_targeting_echo_dict = planner_targeting_echo_instance.to_dict()
# create an instance of PlannerTargetingEcho from a dict
planner_targeting_echo_from_dict = PlannerTargetingEcho.from_dict(planner_targeting_echo_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


