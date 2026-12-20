# PlannerMonth

Estimated searches in one calendar month (1-12).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**year** | **int** |  | 
**month** | **int** |  | 
**searches** | **int** |  | [optional] 

## Example

```python
from flowhunt.models.planner_month import PlannerMonth

# TODO update the JSON string below
json = "{}"
# create an instance of PlannerMonth from a JSON string
planner_month_instance = PlannerMonth.from_json(json)
# print the JSON string representation of the object
print(PlannerMonth.to_json())

# convert the object into a dict
planner_month_dict = planner_month_instance.to_dict()
# create an instance of PlannerMonth from a dict
planner_month_from_dict = PlannerMonth.from_dict(planner_month_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


