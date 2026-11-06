# AmICitedPromptDetailTrend

Date axis, providers, and per-scope series for the prompt trend chart.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**dates** | **List[str]** |  | 
**providers** | [**List[AmICitedPromptTrendProvider]**](AmICitedPromptTrendProvider.md) |  | 
**series_by_scope** | **Dict[str, List[AmICitedPromptTrendSeries]]** |  | 

## Example

```python
from flowhunt.models.am_i_cited_prompt_detail_trend import AmICitedPromptDetailTrend

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedPromptDetailTrend from a JSON string
am_i_cited_prompt_detail_trend_instance = AmICitedPromptDetailTrend.from_json(json)
# print the JSON string representation of the object
print(AmICitedPromptDetailTrend.to_json())

# convert the object into a dict
am_i_cited_prompt_detail_trend_dict = am_i_cited_prompt_detail_trend_instance.to_dict()
# create an instance of AmICitedPromptDetailTrend from a dict
am_i_cited_prompt_detail_trend_from_dict = AmICitedPromptDetailTrend.from_dict(am_i_cited_prompt_detail_trend_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


