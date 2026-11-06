# AmICitedEshopOrderSequence

Every order carrying one lifecycle label, and what it earned.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**label** | **str** |  | 
**orders** | **int** |  | 
**revenue_net_micros** | **int** |  | 
**aov_micros** | **float** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_order_sequence import AmICitedEshopOrderSequence

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopOrderSequence from a JSON string
am_i_cited_eshop_order_sequence_instance = AmICitedEshopOrderSequence.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopOrderSequence.to_json())

# convert the object into a dict
am_i_cited_eshop_order_sequence_dict = am_i_cited_eshop_order_sequence_instance.to_dict()
# create an instance of AmICitedEshopOrderSequence from a dict
am_i_cited_eshop_order_sequence_from_dict = AmICitedEshopOrderSequence.from_dict(am_i_cited_eshop_order_sequence_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


