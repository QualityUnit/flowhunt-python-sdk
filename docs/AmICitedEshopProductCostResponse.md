# AmICitedEshopProductCostResponse

One product's purchase cost over one period.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**product_key** | **str** |  | 
**effective_from** | **date** |  | 
**effective_to** | **date** |  | 
**unit_cost_micros** | **int** |  | 
**cost_source** | **str** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_product_cost_response import AmICitedEshopProductCostResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopProductCostResponse from a JSON string
am_i_cited_eshop_product_cost_response_instance = AmICitedEshopProductCostResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopProductCostResponse.to_json())

# convert the object into a dict
am_i_cited_eshop_product_cost_response_dict = am_i_cited_eshop_product_cost_response_instance.to_dict()
# create an instance of AmICitedEshopProductCostResponse from a dict
am_i_cited_eshop_product_cost_response_from_dict = AmICitedEshopProductCostResponse.from_dict(am_i_cited_eshop_product_cost_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


