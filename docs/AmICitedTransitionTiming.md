# AmICitedTransitionTiming

How long customers take to place their (from_sequence + 1)-th order.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**from_sequence** | **int** |  | 
**customer_count** | **int** |  | 
**median_days** | **float** |  | 
**average_days** | **float** | Null when nobody made this transition inside the window. | 

## Example

```python
from flowhunt.models.am_i_cited_transition_timing import AmICitedTransitionTiming

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedTransitionTiming from a JSON string
am_i_cited_transition_timing_instance = AmICitedTransitionTiming.from_json(json)
# print the JSON string representation of the object
print(AmICitedTransitionTiming.to_json())

# convert the object into a dict
am_i_cited_transition_timing_dict = am_i_cited_transition_timing_instance.to_dict()
# create an instance of AmICitedTransitionTiming from a dict
am_i_cited_transition_timing_from_dict = AmICitedTransitionTiming.from_dict(am_i_cited_transition_timing_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


