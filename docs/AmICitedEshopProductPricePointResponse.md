# AmICitedEshopProductPricePointResponse

One product's achieved unit price on one day it sold.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**product_key** | **str** |  | 
**var_date** | **date** |  | 
**unit_price_micros** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_product_price_point_response import AmICitedEshopProductPricePointResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopProductPricePointResponse from a JSON string
am_i_cited_eshop_product_price_point_response_instance = AmICitedEshopProductPricePointResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopProductPricePointResponse.to_json())

# convert the object into a dict
am_i_cited_eshop_product_price_point_response_dict = am_i_cited_eshop_product_price_point_response_instance.to_dict()
# create an instance of AmICitedEshopProductPricePointResponse from a dict
am_i_cited_eshop_product_price_point_response_from_dict = AmICitedEshopProductPricePointResponse.from_dict(am_i_cited_eshop_product_price_point_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


