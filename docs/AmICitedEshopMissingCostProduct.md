# AmICitedEshopMissingCostProduct

One product whose margin is currently a guess.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**product_key** | **str** |  | 
**sku** | **str** |  | 
**product_name** | **str** |  | 
**units** | **float** |  | 
**revenue_net_micros** | **int** |  | 
**assumed_revenue_micros** | **int** |  | 
**assumed_cost_micros** | **int** |  | 
**share_of_own_revenue_assumed** | **float** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_missing_cost_product import AmICitedEshopMissingCostProduct

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopMissingCostProduct from a JSON string
am_i_cited_eshop_missing_cost_product_instance = AmICitedEshopMissingCostProduct.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopMissingCostProduct.to_json())

# convert the object into a dict
am_i_cited_eshop_missing_cost_product_dict = am_i_cited_eshop_missing_cost_product_instance.to_dict()
# create an instance of AmICitedEshopMissingCostProduct from a dict
am_i_cited_eshop_missing_cost_product_from_dict = AmICitedEshopMissingCostProduct.from_dict(am_i_cited_eshop_missing_cost_product_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


