# AmICitedSentimentMention

One scored brand mention and the sentence of the answer it came from.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**prompt_id** | **str** |  | 
**prompt** | **str** |  | [optional] 
**provider** | **str** |  | 
**brand_name** | **str** |  | 
**domain** | **str** |  | [optional] 
**is_you** | **bool** |  | 
**sentiment** | **int** |  | 
**band** | **str** |  | 
**excerpt** | **str** |  | [optional] 
**observed_at** | **datetime** |  | 
**response_id** | **str** |  | 

## Example

```python
from flowhunt.models.am_i_cited_sentiment_mention import AmICitedSentimentMention

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedSentimentMention from a JSON string
am_i_cited_sentiment_mention_instance = AmICitedSentimentMention.from_json(json)
# print the JSON string representation of the object
print(AmICitedSentimentMention.to_json())

# convert the object into a dict
am_i_cited_sentiment_mention_dict = am_i_cited_sentiment_mention_instance.to_dict()
# create an instance of AmICitedSentimentMention from a dict
am_i_cited_sentiment_mention_from_dict = AmICitedSentimentMention.from_dict(am_i_cited_sentiment_mention_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


