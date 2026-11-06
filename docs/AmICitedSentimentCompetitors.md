# AmICitedSentimentCompetitors

The competitors the reader tracks, taken together.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**count** | **int** |  | [optional] [default to 0]
**scored** | **int** |  | [optional] [default to 0]
**avg** | **float** |  | [optional] 
**prev_avg** | **float** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_sentiment_competitors import AmICitedSentimentCompetitors

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedSentimentCompetitors from a JSON string
am_i_cited_sentiment_competitors_instance = AmICitedSentimentCompetitors.from_json(json)
# print the JSON string representation of the object
print(AmICitedSentimentCompetitors.to_json())

# convert the object into a dict
am_i_cited_sentiment_competitors_dict = am_i_cited_sentiment_competitors_instance.to_dict()
# create an instance of AmICitedSentimentCompetitors from a dict
am_i_cited_sentiment_competitors_from_dict = AmICitedSentimentCompetitors.from_dict(am_i_cited_sentiment_competitors_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


