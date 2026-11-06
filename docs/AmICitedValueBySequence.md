# AmICitedValueBySequence

Average revenue and contribution at one position in the order history.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**order_sequence** | **int** | 6 means the 6th order or later. | 
**order_count** | **int** |  | 
**average_revenue_micros** | **float** | An estimate on any multi-order day -- the mart carries no real per-order split, so a day&#39;s revenue is divided evenly across its orders before it is averaged. | 
**average_cm2_micros** | **float** |  | 

## Example

```python
from flowhunt.models.am_i_cited_value_by_sequence import AmICitedValueBySequence

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedValueBySequence from a JSON string
am_i_cited_value_by_sequence_instance = AmICitedValueBySequence.from_json(json)
# print the JSON string representation of the object
print(AmICitedValueBySequence.to_json())

# convert the object into a dict
am_i_cited_value_by_sequence_dict = am_i_cited_value_by_sequence_instance.to_dict()
# create an instance of AmICitedValueBySequence from a dict
am_i_cited_value_by_sequence_from_dict = AmICitedValueBySequence.from_dict(am_i_cited_value_by_sequence_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


