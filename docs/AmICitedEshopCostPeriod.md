# AmICitedEshopCostPeriod

One period the operator recorded a purchase cost for.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**effective_from** | **date** |  | 
**effective_to** | **date** |  | 
**unit_cost_micros** | **int** |  | 
**cost_source** | **str** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_cost_period import AmICitedEshopCostPeriod

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopCostPeriod from a JSON string
am_i_cited_eshop_cost_period_instance = AmICitedEshopCostPeriod.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopCostPeriod.to_json())

# convert the object into a dict
am_i_cited_eshop_cost_period_dict = am_i_cited_eshop_cost_period_instance.to_dict()
# create an instance of AmICitedEshopCostPeriod from a dict
am_i_cited_eshop_cost_period_from_dict = AmICitedEshopCostPeriod.from_dict(am_i_cited_eshop_cost_period_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


