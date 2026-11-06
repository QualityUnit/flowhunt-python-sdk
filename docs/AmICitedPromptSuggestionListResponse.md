# AmICitedPromptSuggestionListResponse

Response payload for a cursor-paginated list of prompt suggestions.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**suggestions** | [**List[AmICitedPromptSuggestionResponse]**](AmICitedPromptSuggestionResponse.md) |  | 
**has_more** | **bool** |  | 
**next_cursor_count** | **int** |  | [optional] 
**next_cursor_id** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_prompt_suggestion_list_response import AmICitedPromptSuggestionListResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedPromptSuggestionListResponse from a JSON string
am_i_cited_prompt_suggestion_list_response_instance = AmICitedPromptSuggestionListResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedPromptSuggestionListResponse.to_json())

# convert the object into a dict
am_i_cited_prompt_suggestion_list_response_dict = am_i_cited_prompt_suggestion_list_response_instance.to_dict()
# create an instance of AmICitedPromptSuggestionListResponse from a dict
am_i_cited_prompt_suggestion_list_response_from_dict = AmICitedPromptSuggestionListResponse.from_dict(am_i_cited_prompt_suggestion_list_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


