# AmICitedEshopAnchorProduct

A product measured by what it pulls into the basket beside it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**product_key** | **str** |  | 
**baskets** | **int** |  | 
**partners** | **int** | Distinct products that ever shared a basket with this one. | 
**share_with_others** | **float** | Baskets where it was not alone, over the baskets holding it at all. Null only for a product in no basket. | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_anchor_product import AmICitedEshopAnchorProduct

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopAnchorProduct from a JSON string
am_i_cited_eshop_anchor_product_instance = AmICitedEshopAnchorProduct.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopAnchorProduct.to_json())

# convert the object into a dict
am_i_cited_eshop_anchor_product_dict = am_i_cited_eshop_anchor_product_instance.to_dict()
# create an instance of AmICitedEshopAnchorProduct from a dict
am_i_cited_eshop_anchor_product_from_dict = AmICitedEshopAnchorProduct.from_dict(am_i_cited_eshop_anchor_product_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


