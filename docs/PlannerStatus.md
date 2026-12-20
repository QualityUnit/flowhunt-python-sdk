# PlannerStatus

Whether a domain can use Keyword Planner, with locally tracked usage.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain_id** | **str** |  | 
**state** | [**PlannerConnectionState**](PlannerConnectionState.md) |  | 
**customer_id** | **str** |  | [optional] 
**currency_code** | **str** |  | [optional] 
**usage** | [**PlannerUsage**](PlannerUsage.md) |  | [optional] 

## Example

```python
from flowhunt.models.planner_status import PlannerStatus

# TODO update the JSON string below
json = "{}"
# create an instance of PlannerStatus from a JSON string
planner_status_instance = PlannerStatus.from_json(json)
# print the JSON string representation of the object
print(PlannerStatus.to_json())

# convert the object into a dict
planner_status_dict = planner_status_instance.to_dict()
# create an instance of PlannerStatus from a dict
planner_status_from_dict = PlannerStatus.from_dict(planner_status_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


