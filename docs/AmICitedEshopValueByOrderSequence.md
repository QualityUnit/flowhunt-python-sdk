# AmICitedEshopValueByOrderSequence

Value of an order at a sequence position customers reached.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**sequence** | **int** |  | 
**observations** | **int** |  | 
**revenue_micros** | **float** |  | 
**contribution_micros** | **float** |  | 
**has_enough_data** | **bool** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_value_by_order_sequence import AmICitedEshopValueByOrderSequence

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopValueByOrderSequence from a JSON string
am_i_cited_eshop_value_by_order_sequence_instance = AmICitedEshopValueByOrderSequence.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopValueByOrderSequence.to_json())

# convert the object into a dict
am_i_cited_eshop_value_by_order_sequence_dict = am_i_cited_eshop_value_by_order_sequence_instance.to_dict()
# create an instance of AmICitedEshopValueByOrderSequence from a dict
am_i_cited_eshop_value_by_order_sequence_from_dict = AmICitedEshopValueByOrderSequence.from_dict(am_i_cited_eshop_value_by_order_sequence_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


