# AmICitedPromptTrendProvider

Provider identifier and label available in the prompt trend chart.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**provider** | **str** |  | 
**label** | **str** |  | 

## Example

```python
from flowhunt.models.am_i_cited_prompt_trend_provider import AmICitedPromptTrendProvider

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedPromptTrendProvider from a JSON string
am_i_cited_prompt_trend_provider_instance = AmICitedPromptTrendProvider.from_json(json)
# print the JSON string representation of the object
print(AmICitedPromptTrendProvider.to_json())

# convert the object into a dict
am_i_cited_prompt_trend_provider_dict = am_i_cited_prompt_trend_provider_instance.to_dict()
# create an instance of AmICitedPromptTrendProvider from a dict
am_i_cited_prompt_trend_provider_from_dict = AmICitedPromptTrendProvider.from_dict(am_i_cited_prompt_trend_provider_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


