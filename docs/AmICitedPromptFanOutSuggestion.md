# AmICitedPromptFanOutSuggestion


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**query_text** | **str** |  | 
**search_volume** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_prompt_fan_out_suggestion import AmICitedPromptFanOutSuggestion

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedPromptFanOutSuggestion from a JSON string
am_i_cited_prompt_fan_out_suggestion_instance = AmICitedPromptFanOutSuggestion.from_json(json)
# print the JSON string representation of the object
print(AmICitedPromptFanOutSuggestion.to_json())

# convert the object into a dict
am_i_cited_prompt_fan_out_suggestion_dict = am_i_cited_prompt_fan_out_suggestion_instance.to_dict()
# create an instance of AmICitedPromptFanOutSuggestion from a dict
am_i_cited_prompt_fan_out_suggestion_from_dict = AmICitedPromptFanOutSuggestion.from_dict(am_i_cited_prompt_fan_out_suggestion_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


