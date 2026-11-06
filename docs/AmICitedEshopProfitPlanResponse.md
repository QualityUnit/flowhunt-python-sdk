# AmICitedEshopProfitPlanResponse

One inclusive company-profit plan period.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**period_start** | **date** |  | 
**period_end** | **date** |  | 
**planned_profit_micros** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_profit_plan_response import AmICitedEshopProfitPlanResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopProfitPlanResponse from a JSON string
am_i_cited_eshop_profit_plan_response_instance = AmICitedEshopProfitPlanResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopProfitPlanResponse.to_json())

# convert the object into a dict
am_i_cited_eshop_profit_plan_response_dict = am_i_cited_eshop_profit_plan_response_instance.to_dict()
# create an instance of AmICitedEshopProfitPlanResponse from a dict
am_i_cited_eshop_profit_plan_response_from_dict = AmICitedEshopProfitPlanResponse.from_dict(am_i_cited_eshop_profit_plan_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


