# AmICitedPromptFanOutSuggestionsResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**List[AmICitedPromptFanOutSuggestion]**](AmICitedPromptFanOutSuggestion.md) |  | 

## Example

```python
from flowhunt.models.am_i_cited_prompt_fan_out_suggestions_response import AmICitedPromptFanOutSuggestionsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedPromptFanOutSuggestionsResponse from a JSON string
am_i_cited_prompt_fan_out_suggestions_response_instance = AmICitedPromptFanOutSuggestionsResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedPromptFanOutSuggestionsResponse.to_json())

# convert the object into a dict
am_i_cited_prompt_fan_out_suggestions_response_dict = am_i_cited_prompt_fan_out_suggestions_response_instance.to_dict()
# create an instance of AmICitedPromptFanOutSuggestionsResponse from a dict
am_i_cited_prompt_fan_out_suggestions_response_from_dict = AmICitedPromptFanOutSuggestionsResponse.from_dict(am_i_cited_prompt_fan_out_suggestions_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


