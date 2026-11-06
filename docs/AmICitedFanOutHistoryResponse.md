# AmICitedFanOutHistoryResponse

How a prompt's fan-out set moved over the requested window.  Built from the append-only ``amicited_query_fanouts`` stream, so it survives the destructive regeneration that overwrites the fan-out table. Empty ``groups`` means no LLM-Scraper engine has reported fan-out for this prompt in the window — not an error.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**prompt_id** | **str** |  | 
**workspace_id** | **str** |  | 
**domain_id** | **str** |  | 
**days** | **int** |  | 
**dates** | **List[str]** |  | 
**totals** | **List[int]** |  | 
**groups** | [**List[AmICitedFanOutHistoryGroup]**](AmICitedFanOutHistoryGroup.md) |  | 

## Example

```python
from flowhunt.models.am_i_cited_fan_out_history_response import AmICitedFanOutHistoryResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedFanOutHistoryResponse from a JSON string
am_i_cited_fan_out_history_response_instance = AmICitedFanOutHistoryResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedFanOutHistoryResponse.to_json())

# convert the object into a dict
am_i_cited_fan_out_history_response_dict = am_i_cited_fan_out_history_response_instance.to_dict()
# create an instance of AmICitedFanOutHistoryResponse from a dict
am_i_cited_fan_out_history_response_from_dict = AmICitedFanOutHistoryResponse.from_dict(am_i_cited_fan_out_history_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


