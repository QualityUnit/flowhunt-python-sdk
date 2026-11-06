# AmICitedEshopProductAffinityResponse

What this product's customers are worth, and what they do next.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**lifetime** | [**AmICitedEshopProductBuyerLifetime**](AmICitedEshopProductBuyerLifetime.md) |  | 
**repeat** | [**AmICitedEshopProductRepeat**](AmICitedEshopProductRepeat.md) |  | 
**next_products** | [**List[AmICitedEshopNextProduct]**](AmICitedEshopNextProduct.md) | Bought strictly after the first order containing this product, so a product that shared the basket is not reported as what came next — that is an attach rate, and the assortment report owns it. | 
**next_order** | [**AmICitedEshopNextOrderGap**](AmICitedEshopNextOrderGap.md) |  | 
**currency_code** | **str** |  | 
**next_product_rows** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_product_affinity_response import AmICitedEshopProductAffinityResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopProductAffinityResponse from a JSON string
am_i_cited_eshop_product_affinity_response_instance = AmICitedEshopProductAffinityResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopProductAffinityResponse.to_json())

# convert the object into a dict
am_i_cited_eshop_product_affinity_response_dict = am_i_cited_eshop_product_affinity_response_instance.to_dict()
# create an instance of AmICitedEshopProductAffinityResponse from a dict
am_i_cited_eshop_product_affinity_response_from_dict = AmICitedEshopProductAffinityResponse.from_dict(am_i_cited_eshop_product_affinity_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


