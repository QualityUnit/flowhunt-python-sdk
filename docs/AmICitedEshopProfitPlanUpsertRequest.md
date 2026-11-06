# AmICitedEshopProfitPlanUpsertRequest

A company-profit target over one inclusive period.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**period_start** | **date** |  | 
**period_end** | **date** |  | 
**planned_profit_micros** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_profit_plan_upsert_request import AmICitedEshopProfitPlanUpsertRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopProfitPlanUpsertRequest from a JSON string
am_i_cited_eshop_profit_plan_upsert_request_instance = AmICitedEshopProfitPlanUpsertRequest.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopProfitPlanUpsertRequest.to_json())

# convert the object into a dict
am_i_cited_eshop_profit_plan_upsert_request_dict = am_i_cited_eshop_profit_plan_upsert_request_instance.to_dict()
# create an instance of AmICitedEshopProfitPlanUpsertRequest from a dict
am_i_cited_eshop_profit_plan_upsert_request_from_dict = AmICitedEshopProfitPlanUpsertRequest.from_dict(am_i_cited_eshop_profit_plan_upsert_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


