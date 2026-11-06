# AmICitedFanOutHistoryGroup

Sub-queries an engine phrased around one shared search term.  A fan-out is a few themes rephrased several ways, so the panel reads as a content brief rather than forty near-duplicate rows. ``term`` is the longest n-gram the group shares; ``None`` marks the remainder that shares nothing.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**term** | **str** |  | [optional] 
**query_count** | **int** |  | 
**queries** | [**List[AmICitedFanOutHistoryQueryItem]**](AmICitedFanOutHistoryQueryItem.md) |  | 

## Example

```python
from flowhunt.models.am_i_cited_fan_out_history_group import AmICitedFanOutHistoryGroup

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedFanOutHistoryGroup from a JSON string
am_i_cited_fan_out_history_group_instance = AmICitedFanOutHistoryGroup.from_json(json)
# print the JSON string representation of the object
print(AmICitedFanOutHistoryGroup.to_json())

# convert the object into a dict
am_i_cited_fan_out_history_group_dict = am_i_cited_fan_out_history_group_instance.to_dict()
# create an instance of AmICitedFanOutHistoryGroup from a dict
am_i_cited_fan_out_history_group_from_dict = AmICitedFanOutHistoryGroup.from_dict(am_i_cited_fan_out_history_group_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


