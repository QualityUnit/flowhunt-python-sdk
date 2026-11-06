# ChatGPTAdsHintSuggestionsResponse

Suggestions plus the context needed to explain an empty list.  Tracked prompts are themselves suggestions, so an empty list means either the domain tracks nothing yet or everything is already a hint. `generated_any` still comes back so the picker can mention that fan-out sub-questions will appear shortly — informational now rather than a blocker.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**suggestions** | [**List[ChatGPTAdsHintSuggestion]**](ChatGPTAdsHintSuggestion.md) | Tracked prompts and their fan-out queries, deduplicated and excluding anything already present as a hint. | [optional] 
**tracked_prompts** | **int** | Prompts tracked for this domain. | [optional] [default to 0]
**generated_any** | **bool** | Whether any fan-out has been generated yet. | [optional] [default to False]
**truncated** | **bool** | True when the list hit its 500-suggestion ceiling or the scan bound, so more may exist than are shown. | [optional] [default to False]

## Example

```python
from flowhunt.models.chat_gpt_ads_hint_suggestions_response import ChatGPTAdsHintSuggestionsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of ChatGPTAdsHintSuggestionsResponse from a JSON string
chat_gpt_ads_hint_suggestions_response_instance = ChatGPTAdsHintSuggestionsResponse.from_json(json)
# print the JSON string representation of the object
print(ChatGPTAdsHintSuggestionsResponse.to_json())

# convert the object into a dict
chat_gpt_ads_hint_suggestions_response_dict = chat_gpt_ads_hint_suggestions_response_instance.to_dict()
# create an instance of ChatGPTAdsHintSuggestionsResponse from a dict
chat_gpt_ads_hint_suggestions_response_from_dict = ChatGPTAdsHintSuggestionsResponse.from_dict(chat_gpt_ads_hint_suggestions_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


