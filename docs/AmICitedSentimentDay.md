# AmICitedSentimentDay

The tracked brand's mean score on one day against every other brand's, and against the tracked competitors'.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**var_date** | **date** |  | 
**you_avg** | **float** |  | [optional] 
**others_avg** | **float** |  | [optional] 
**competitors_avg** | **float** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_sentiment_day import AmICitedSentimentDay

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedSentimentDay from a JSON string
am_i_cited_sentiment_day_instance = AmICitedSentimentDay.from_json(json)
# print the JSON string representation of the object
print(AmICitedSentimentDay.to_json())

# convert the object into a dict
am_i_cited_sentiment_day_dict = am_i_cited_sentiment_day_instance.to_dict()
# create an instance of AmICitedSentimentDay from a dict
am_i_cited_sentiment_day_from_dict = AmICitedSentimentDay.from_dict(am_i_cited_sentiment_day_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


