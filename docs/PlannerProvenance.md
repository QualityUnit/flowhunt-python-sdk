# PlannerProvenance

Where Planner numbers came from and how old they are.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**source** | **str** |  | [optional] [default to 'google_ads_keyword_planner']
**customer_id** | **str** |  | 
**currency_code** | **str** | Currency of the bid estimates, from the advertiser account. | [optional] 
**fetched_at** | **datetime** |  | 
**cached** | **bool** |  | 
**historical_period** | **str** |  | [optional] [default to 'last_12_months']
**targeting** | [**PlannerTargetingEcho**](PlannerTargetingEcho.md) |  | 

## Example

```python
from flowhunt.models.planner_provenance import PlannerProvenance

# TODO update the JSON string below
json = "{}"
# create an instance of PlannerProvenance from a JSON string
planner_provenance_instance = PlannerProvenance.from_json(json)
# print the JSON string representation of the object
print(PlannerProvenance.to_json())

# convert the object into a dict
planner_provenance_dict = planner_provenance_instance.to_dict()
# create an instance of PlannerProvenance from a dict
planner_provenance_from_dict = PlannerProvenance.from_dict(planner_provenance_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


