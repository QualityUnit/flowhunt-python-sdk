# AmICitedEshopProductRepeat

How often this product's buyers buy it again.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**buyers** | **int** |  | 
**repeat_buyers** | **int** |  | 
**orders_with_product** | **float** | Counted in orders, not units: two bottles in one basket is one decision to buy. | 
**repeat_rate** | **float** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_product_repeat import AmICitedEshopProductRepeat

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopProductRepeat from a JSON string
am_i_cited_eshop_product_repeat_instance = AmICitedEshopProductRepeat.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopProductRepeat.to_json())

# convert the object into a dict
am_i_cited_eshop_product_repeat_dict = am_i_cited_eshop_product_repeat_instance.to_dict()
# create an instance of AmICitedEshopProductRepeat from a dict
am_i_cited_eshop_product_repeat_from_dict = AmICitedEshopProductRepeat.from_dict(am_i_cited_eshop_product_repeat_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


