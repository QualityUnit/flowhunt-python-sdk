# AmICitedEshopAttachRatePair

One pair of products bought in the same order, anchor first.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**anchor_product_key** | **str** |  | 
**anchor_product_name** | **str** |  | 
**anchor_orders** | **int** |  | 
**paired_product_key** | **str** |  | 
**paired_product_name** | **str** |  | 
**pair_orders** | **int** |  | 
**attach_rate** | **float** | Null only when the anchor itself has no orders, which cannot happen for a pair drawn from its own order lines. | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_attach_rate_pair import AmICitedEshopAttachRatePair

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopAttachRatePair from a JSON string
am_i_cited_eshop_attach_rate_pair_instance = AmICitedEshopAttachRatePair.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopAttachRatePair.to_json())

# convert the object into a dict
am_i_cited_eshop_attach_rate_pair_dict = am_i_cited_eshop_attach_rate_pair_instance.to_dict()
# create an instance of AmICitedEshopAttachRatePair from a dict
am_i_cited_eshop_attach_rate_pair_from_dict = AmICitedEshopAttachRatePair.from_dict(am_i_cited_eshop_attach_rate_pair_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


