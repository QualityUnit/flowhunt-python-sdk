# AmICitedEshopProductIdentity

What the product is, as the catalogue and the mart currently agree.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**product_key** | **str** |  | 
**product_name** | **str** |  | 
**sku** | **str** |  | 
**ean** | **str** |  | 
**category_path** | **str** |  | 
**brand** | **str** |  | 
**product_url** | **str** | The product&#39;s page on the shop; empty when it has none. | 
**is_listed** | **bool** | Whether a current catalogue entry could be matched to this. | 
**stock_quantity** | **float** | Null when unmatched or the catalogue does not track stock. | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_product_identity import AmICitedEshopProductIdentity

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopProductIdentity from a JSON string
am_i_cited_eshop_product_identity_instance = AmICitedEshopProductIdentity.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopProductIdentity.to_json())

# convert the object into a dict
am_i_cited_eshop_product_identity_dict = am_i_cited_eshop_product_identity_instance.to_dict()
# create an instance of AmICitedEshopProductIdentity from a dict
am_i_cited_eshop_product_identity_from_dict = AmICitedEshopProductIdentity.from_dict(am_i_cited_eshop_product_identity_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


