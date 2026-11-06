# AmICitedIntentSeriesResponse

Ranked keywords per day, split by search intent.  Always carries the `unlabelled` band alongside the closed set: the bands sum to the same total `KeywordRankBandsChart`'s own `keywords` series reports for the same window, and a response that dropped a band silently would draw fewer keywords than the report beside it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**bands** | [**List[AmICitedIntentBandSeries]**](AmICitedIntentBandSeries.md) |  | 

## Example

```python
from flowhunt.models.am_i_cited_intent_series_response import AmICitedIntentSeriesResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedIntentSeriesResponse from a JSON string
am_i_cited_intent_series_response_instance = AmICitedIntentSeriesResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedIntentSeriesResponse.to_json())

# convert the object into a dict
am_i_cited_intent_series_response_dict = am_i_cited_intent_series_response_instance.to_dict()
# create an instance of AmICitedIntentSeriesResponse from a dict
am_i_cited_intent_series_response_from_dict = AmICitedIntentSeriesResponse.from_dict(am_i_cited_intent_series_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


