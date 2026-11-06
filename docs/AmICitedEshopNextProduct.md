# AmICitedEshopNextProduct

A product these customers bought after this one.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**product_key** | **str** |  | 
**product_name** | **str** |  | 
**customers** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_next_product import AmICitedEshopNextProduct

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopNextProduct from a JSON string
am_i_cited_eshop_next_product_instance = AmICitedEshopNextProduct.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopNextProduct.to_json())

# convert the object into a dict
am_i_cited_eshop_next_product_dict = am_i_cited_eshop_next_product_instance.to_dict()
# create an instance of AmICitedEshopNextProduct from a dict
am_i_cited_eshop_next_product_from_dict = AmICitedEshopNextProduct.from_dict(am_i_cited_eshop_next_product_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


