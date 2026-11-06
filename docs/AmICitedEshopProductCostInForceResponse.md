# AmICitedEshopProductCostInForceResponse

What one product costs as of a date — one row per product, not per period.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**product_key** | **str** |  | 
**effective_from** | **date** |  | 
**unit_cost_micros** | **int** |  | 
**cost_source** | **str** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_product_cost_in_force_response import AmICitedEshopProductCostInForceResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopProductCostInForceResponse from a JSON string
am_i_cited_eshop_product_cost_in_force_response_instance = AmICitedEshopProductCostInForceResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopProductCostInForceResponse.to_json())

# convert the object into a dict
am_i_cited_eshop_product_cost_in_force_response_dict = am_i_cited_eshop_product_cost_in_force_response_instance.to_dict()
# create an instance of AmICitedEshopProductCostInForceResponse from a dict
am_i_cited_eshop_product_cost_in_force_response_from_dict = AmICitedEshopProductCostInForceResponse.from_dict(am_i_cited_eshop_product_cost_in_force_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


