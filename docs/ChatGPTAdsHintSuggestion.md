# ChatGPTAdsHintSuggestion

One question offered as a context hint.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**query_text** | **str** | The question, as tracked or generated. | 
**source** | **str** | &#x60;prompt&#x60; for a question the domain tracks directly, &#x60;fan_out&#x60; for one AmICited derived from a tracked prompt. | [optional] [default to 'fan_out']
**category** | **str** | Fan-out category. | [optional] 
**search_volume** | **int** | Monthly search volume, when the keyword lookup has run. | [optional] 
**cpc** | **float** | Average CPC, when available. | [optional] 
**competition** | **float** | Competition as a 0-100 index. | [optional] 
**query_relevancy** | **float** | Semantic closeness to the domain&#39;s cited pages (0..1). | [optional] 

## Example

```python
from flowhunt.models.chat_gpt_ads_hint_suggestion import ChatGPTAdsHintSuggestion

# TODO update the JSON string below
json = "{}"
# create an instance of ChatGPTAdsHintSuggestion from a JSON string
chat_gpt_ads_hint_suggestion_instance = ChatGPTAdsHintSuggestion.from_json(json)
# print the JSON string representation of the object
print(ChatGPTAdsHintSuggestion.to_json())

# convert the object into a dict
chat_gpt_ads_hint_suggestion_dict = chat_gpt_ads_hint_suggestion_instance.to_dict()
# create an instance of ChatGPTAdsHintSuggestion from a dict
chat_gpt_ads_hint_suggestion_from_dict = ChatGPTAdsHintSuggestion.from_dict(chat_gpt_ads_hint_suggestion_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


