# AmICitedPromptUpdateRequest

Request body with the editable fields of an AmICited prompt.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**content** | **str** |  | [optional] 
**tag_id** | **str** | Set to null to clear | [optional] 
**schedule** | [**AmICitedPromptSchedule**](AmICitedPromptSchedule.md) |  | [optional] 
**semantic_map_enabled** | **bool** |  | [optional] 
**country** | **str** | ISO alpha-2 tracking country | [optional] 
**providers** | **List[str]** | Scraper-provider allow-list; null clears (falls back to all enabled providers); an empty list is invalid. Only applied when the field is present in the request body. | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_prompt_update_request import AmICitedPromptUpdateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedPromptUpdateRequest from a JSON string
am_i_cited_prompt_update_request_instance = AmICitedPromptUpdateRequest.from_json(json)
# print the JSON string representation of the object
print(AmICitedPromptUpdateRequest.to_json())

# convert the object into a dict
am_i_cited_prompt_update_request_dict = am_i_cited_prompt_update_request_instance.to_dict()
# create an instance of AmICitedPromptUpdateRequest from a dict
am_i_cited_prompt_update_request_from_dict = AmICitedPromptUpdateRequest.from_dict(am_i_cited_prompt_update_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


