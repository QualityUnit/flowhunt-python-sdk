# AmICitedIntentSeriesPoint

One day of one intent band's ranked-keyword count.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**day** | **date** |  | 
**value** | **float** |  | 

## Example

```python
from flowhunt.models.am_i_cited_intent_series_point import AmICitedIntentSeriesPoint

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedIntentSeriesPoint from a JSON string
am_i_cited_intent_series_point_instance = AmICitedIntentSeriesPoint.from_json(json)
# print the JSON string representation of the object
print(AmICitedIntentSeriesPoint.to_json())

# convert the object into a dict
am_i_cited_intent_series_point_dict = am_i_cited_intent_series_point_instance.to_dict()
# create an instance of AmICitedIntentSeriesPoint from a dict
am_i_cited_intent_series_point_from_dict = AmICitedIntentSeriesPoint.from_dict(am_i_cited_intent_series_point_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


