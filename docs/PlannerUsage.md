# PlannerUsage

Locally tracked Planner usage; never a guess at Google's own balance.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**day** | **str** |  | 
**attempts** | **int** |  | 
**deliveries** | **int** |  | 
**daily_limit** | **int** |  | 
**max_concurrent** | **int** |  | 

## Example

```python
from flowhunt.models.planner_usage import PlannerUsage

# TODO update the JSON string below
json = "{}"
# create an instance of PlannerUsage from a JSON string
planner_usage_instance = PlannerUsage.from_json(json)
# print the JSON string representation of the object
print(PlannerUsage.to_json())

# convert the object into a dict
planner_usage_dict = planner_usage_instance.to_dict()
# create an instance of PlannerUsage from a dict
planner_usage_from_dict = PlannerUsage.from_dict(planner_usage_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


