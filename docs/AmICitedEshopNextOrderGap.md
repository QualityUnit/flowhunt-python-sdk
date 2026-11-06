# AmICitedEshopNextOrderGap

How long this product's buyers take to order again.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**customers** | **int** | Those who came back at all. A customer with no later order contributes nothing rather than a zero — they have not taken no time to return, they have not returned. | 
**average_days** | **float** |  | 
**median_days** | **float** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_next_order_gap import AmICitedEshopNextOrderGap

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopNextOrderGap from a JSON string
am_i_cited_eshop_next_order_gap_instance = AmICitedEshopNextOrderGap.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopNextOrderGap.to_json())

# convert the object into a dict
am_i_cited_eshop_next_order_gap_dict = am_i_cited_eshop_next_order_gap_instance.to_dict()
# create an instance of AmICitedEshopNextOrderGap from a dict
am_i_cited_eshop_next_order_gap_from_dict = AmICitedEshopNextOrderGap.from_dict(am_i_cited_eshop_next_order_gap_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


