# AmICitedPromptSuggestionsResponse

Response payload for AI-generated prompt suggestions from a URL.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**prompts** | **List[str]** |  | 
**source_url** | **str** |  | 
**count** | **int** |  | 
**preview_prompt** | **str** |  | 
**ideal_response** | **str** |  | 

## Example

```python
from flowhunt.models.am_i_cited_prompt_suggestions_response import AmICitedPromptSuggestionsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedPromptSuggestionsResponse from a JSON string
am_i_cited_prompt_suggestions_response_instance = AmICitedPromptSuggestionsResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedPromptSuggestionsResponse.to_json())

# convert the object into a dict
am_i_cited_prompt_suggestions_response_dict = am_i_cited_prompt_suggestions_response_instance.to_dict()
# create an instance of AmICitedPromptSuggestionsResponse from a dict
am_i_cited_prompt_suggestions_response_from_dict = AmICitedPromptSuggestionsResponse.from_dict(am_i_cited_prompt_suggestions_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


