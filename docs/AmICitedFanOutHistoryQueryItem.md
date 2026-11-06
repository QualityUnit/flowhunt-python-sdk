# AmICitedFanOutHistoryQueryItem

One sub-query's life across the requested window.  ``presence`` is aligned index-for-index with the response's ``dates``, so a client renders the row without re-deriving the calendar.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**query_text** | **str** |  | 
**providers** | **List[str]** |  | 
**first_seen** | **datetime** |  | [optional] 
**last_seen** | **datetime** |  | [optional] 
**observations** | **int** |  | 
**days_seen** | **int** |  | 
**presence** | **List[bool]** |  | 
**status** | **str** |  | 

## Example

```python
from flowhunt.models.am_i_cited_fan_out_history_query_item import AmICitedFanOutHistoryQueryItem

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedFanOutHistoryQueryItem from a JSON string
am_i_cited_fan_out_history_query_item_instance = AmICitedFanOutHistoryQueryItem.from_json(json)
# print the JSON string representation of the object
print(AmICitedFanOutHistoryQueryItem.to_json())

# convert the object into a dict
am_i_cited_fan_out_history_query_item_dict = am_i_cited_fan_out_history_query_item_instance.to_dict()
# create an instance of AmICitedFanOutHistoryQueryItem from a dict
am_i_cited_fan_out_history_query_item_from_dict = AmICitedFanOutHistoryQueryItem.from_dict(am_i_cited_fan_out_history_query_item_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


