# AmICitedEshopProfitPlanComparison

The active profit plan compared with measured profit to date.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**period_start** | **date** |  | 
**period_end** | **date** |  | 
**planned_profit_micros** | **int** |  | 
**actual_profit_micros** | **int** |  | 
**observed_days** | **int** |  | 
**period_days** | **int** |  | 
**gap_micros** | **int** |  | 
**unavailable_reason** | **str** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_profit_plan_comparison import AmICitedEshopProfitPlanComparison

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopProfitPlanComparison from a JSON string
am_i_cited_eshop_profit_plan_comparison_instance = AmICitedEshopProfitPlanComparison.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopProfitPlanComparison.to_json())

# convert the object into a dict
am_i_cited_eshop_profit_plan_comparison_dict = am_i_cited_eshop_profit_plan_comparison_instance.to_dict()
# create an instance of AmICitedEshopProfitPlanComparison from a dict
am_i_cited_eshop_profit_plan_comparison_from_dict = AmICitedEshopProfitPlanComparison.from_dict(am_i_cited_eshop_profit_plan_comparison_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


