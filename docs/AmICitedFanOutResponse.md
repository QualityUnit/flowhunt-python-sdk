# AmICitedFanOutResponse

Response payload for a prompt's stored fan-out queries.  ``generated_at`` is ``None`` when the prompt has no fan-out yet; the UI uses it both as the \"last generated\" timestamp and to drive its empty state.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**prompt_id** | **str** |  | 
**workspace_id** | **str** |  | 
**domain_id** | **str** |  | 
**generated_at** | **datetime** |  | [optional] 
**count** | **int** |  | 
**queries** | [**List[AmICitedFanOutQueryItem]**](AmICitedFanOutQueryItem.md) |  | 

## Example

```python
from flowhunt.models.am_i_cited_fan_out_response import AmICitedFanOutResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedFanOutResponse from a JSON string
am_i_cited_fan_out_response_instance = AmICitedFanOutResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedFanOutResponse.to_json())

# convert the object into a dict
am_i_cited_fan_out_response_dict = am_i_cited_fan_out_response_instance.to_dict()
# create an instance of AmICitedFanOutResponse from a dict
am_i_cited_fan_out_response_from_dict = AmICitedFanOutResponse.from_dict(am_i_cited_fan_out_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


