# AmICitedEshopBuyerType

One side of the B2B/B2C split: its size, basket and typical costs.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**buyer_type** | **str** |  | 
**orders** | **int** |  | 
**revenue_net_micros** | **int** |  | 
**has_confidence** | **bool** | Whether this side has enough orders for its ratios to mean anything -- this shop&#39;s B2B side can be a few dozen orders. | 
**aov_micros** | **float** |  | 
**avg_items_per_order** | **float** |  | 
**avg_units_per_order** | **float** |  | 
**avg_discount_micros** | **float** |  | 
**avg_payment_fee_micros** | **float** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_buyer_type import AmICitedEshopBuyerType

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopBuyerType from a JSON string
am_i_cited_eshop_buyer_type_instance = AmICitedEshopBuyerType.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopBuyerType.to_json())

# convert the object into a dict
am_i_cited_eshop_buyer_type_dict = am_i_cited_eshop_buyer_type_instance.to_dict()
# create an instance of AmICitedEshopBuyerType from a dict
am_i_cited_eshop_buyer_type_from_dict = AmICitedEshopBuyerType.from_dict(am_i_cited_eshop_buyer_type_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


