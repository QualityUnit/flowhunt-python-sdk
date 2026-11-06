# AmICitedIntentBandSeries

One search intent's ranked-keyword count, day by day.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**intent** | **str** | One of the closed intent set, or &#x60;unlabelled&#x60; for a keyword the classification pass has not reached yet. | 
**points** | [**List[AmICitedIntentSeriesPoint]**](AmICitedIntentSeriesPoint.md) |  | 

## Example

```python
from flowhunt.models.am_i_cited_intent_band_series import AmICitedIntentBandSeries

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedIntentBandSeries from a JSON string
am_i_cited_intent_band_series_instance = AmICitedIntentBandSeries.from_json(json)
# print the JSON string representation of the object
print(AmICitedIntentBandSeries.to_json())

# convert the object into a dict
am_i_cited_intent_band_series_dict = am_i_cited_intent_band_series_instance.to_dict()
# create an instance of AmICitedIntentBandSeries from a dict
am_i_cited_intent_band_series_from_dict = AmICitedIntentBandSeries.from_dict(am_i_cited_intent_band_series_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


