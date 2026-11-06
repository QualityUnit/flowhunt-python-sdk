# AmICitedPromptSuggestionResponse

Response payload representing a single AmICited prompt suggestion.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**suggestion_id** | **str** |  | 
**workspace_id** | **str** |  | 
**domain_id** | **str** |  | 
**prompt_id** | **str** |  | [optional] 
**title** | **str** |  | 
**source_type** | **str** |  | 
**occurrence_count** | **int** |  | 
**first_seen** | **datetime** |  | 
**last_seen** | **datetime** |  | 
**created_at** | **datetime** |  | 
**updated_at** | **datetime** |  | 

## Example

```python
from flowhunt.models.am_i_cited_prompt_suggestion_response import AmICitedPromptSuggestionResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedPromptSuggestionResponse from a JSON string
am_i_cited_prompt_suggestion_response_instance = AmICitedPromptSuggestionResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedPromptSuggestionResponse.to_json())

# convert the object into a dict
am_i_cited_prompt_suggestion_response_dict = am_i_cited_prompt_suggestion_response_instance.to_dict()
# create an instance of AmICitedPromptSuggestionResponse from a dict
am_i_cited_prompt_suggestion_response_from_dict = AmICitedPromptSuggestionResponse.from_dict(am_i_cited_prompt_suggestion_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


