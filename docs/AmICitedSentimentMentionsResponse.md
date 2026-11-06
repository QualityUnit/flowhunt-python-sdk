# AmICitedSentimentMentionsResponse

One page of scored mentions, lowest score first.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**range** | [**AmICitedMetricsRange**](AmICitedMetricsRange.md) |  | 
**total** | **int** |  | 
**items** | [**List[AmICitedSentimentMention]**](AmICitedSentimentMention.md) |  | 

## Example

```python
from flowhunt.models.am_i_cited_sentiment_mentions_response import AmICitedSentimentMentionsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedSentimentMentionsResponse from a JSON string
am_i_cited_sentiment_mentions_response_instance = AmICitedSentimentMentionsResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedSentimentMentionsResponse.to_json())

# convert the object into a dict
am_i_cited_sentiment_mentions_response_dict = am_i_cited_sentiment_mentions_response_instance.to_dict()
# create an instance of AmICitedSentimentMentionsResponse from a dict
am_i_cited_sentiment_mentions_response_from_dict = AmICitedSentimentMentionsResponse.from_dict(am_i_cited_sentiment_mentions_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


