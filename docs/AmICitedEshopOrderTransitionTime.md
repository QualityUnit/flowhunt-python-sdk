# AmICitedEshopOrderTransitionTime

Observed gap between two successive order positions.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**from_sequence** | **int** |  | 
**to_sequence** | **int** |  | 
**observations** | **int** |  | 
**average_days** | **float** |  | 
**has_enough_data** | **bool** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_order_transition_time import AmICitedEshopOrderTransitionTime

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopOrderTransitionTime from a JSON string
am_i_cited_eshop_order_transition_time_instance = AmICitedEshopOrderTransitionTime.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopOrderTransitionTime.to_json())

# convert the object into a dict
am_i_cited_eshop_order_transition_time_dict = am_i_cited_eshop_order_transition_time_instance.to_dict()
# create an instance of AmICitedEshopOrderTransitionTime from a dict
am_i_cited_eshop_order_transition_time_from_dict = AmICitedEshopOrderTransitionTime.from_dict(am_i_cited_eshop_order_transition_time_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


