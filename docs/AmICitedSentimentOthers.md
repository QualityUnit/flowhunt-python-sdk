# AmICitedSentimentOthers

Every brand but the tracked one, taken together.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**scored** | **int** |  | 
**avg** | **float** |  | [optional] 
**prev_avg** | **float** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_sentiment_others import AmICitedSentimentOthers

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedSentimentOthers from a JSON string
am_i_cited_sentiment_others_instance = AmICitedSentimentOthers.from_json(json)
# print the JSON string representation of the object
print(AmICitedSentimentOthers.to_json())

# convert the object into a dict
am_i_cited_sentiment_others_dict = am_i_cited_sentiment_others_instance.to_dict()
# create an instance of AmICitedSentimentOthers from a dict
am_i_cited_sentiment_others_from_dict = AmICitedSentimentOthers.from_dict(am_i_cited_sentiment_others_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


