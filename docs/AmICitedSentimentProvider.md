# AmICitedSentimentProvider

The tracked brand's mean score in one AI engine against the other brands'.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**provider** | **str** |  | 
**you_scored** | **int** |  | 
**you_avg** | **float** |  | [optional] 
**others_scored** | **int** |  | 
**others_avg** | **float** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_sentiment_provider import AmICitedSentimentProvider

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedSentimentProvider from a JSON string
am_i_cited_sentiment_provider_instance = AmICitedSentimentProvider.from_json(json)
# print the JSON string representation of the object
print(AmICitedSentimentProvider.to_json())

# convert the object into a dict
am_i_cited_sentiment_provider_dict = am_i_cited_sentiment_provider_instance.to_dict()
# create an instance of AmICitedSentimentProvider from a dict
am_i_cited_sentiment_provider_from_dict = AmICitedSentimentProvider.from_dict(am_i_cited_sentiment_provider_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


