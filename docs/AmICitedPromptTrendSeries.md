# AmICitedPromptTrendSeries

A single host's value series for the prompt trend chart.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**label** | **str** |  | 
**domain** | **str** |  | [optional] 
**is_you** | **bool** |  | 
**data** | **List[float]** |  | 

## Example

```python
from flowhunt.models.am_i_cited_prompt_trend_series import AmICitedPromptTrendSeries

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedPromptTrendSeries from a JSON string
am_i_cited_prompt_trend_series_instance = AmICitedPromptTrendSeries.from_json(json)
# print the JSON string representation of the object
print(AmICitedPromptTrendSeries.to_json())

# convert the object into a dict
am_i_cited_prompt_trend_series_dict = am_i_cited_prompt_trend_series_instance.to_dict()
# create an instance of AmICitedPromptTrendSeries from a dict
am_i_cited_prompt_trend_series_from_dict = AmICitedPromptTrendSeries.from_dict(am_i_cited_prompt_trend_series_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


