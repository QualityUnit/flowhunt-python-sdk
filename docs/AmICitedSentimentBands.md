# AmICitedSentimentBands

Where a score stops reading as negative and starts reading as positive.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**negative_below** | **int** |  | 
**positive_above** | **int** |  | 
**min_scored** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_sentiment_bands import AmICitedSentimentBands

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedSentimentBands from a JSON string
am_i_cited_sentiment_bands_instance = AmICitedSentimentBands.from_json(json)
# print the JSON string representation of the object
print(AmICitedSentimentBands.to_json())

# convert the object into a dict
am_i_cited_sentiment_bands_dict = am_i_cited_sentiment_bands_instance.to_dict()
# create an instance of AmICitedSentimentBands from a dict
am_i_cited_sentiment_bands_from_dict = AmICitedSentimentBands.from_dict(am_i_cited_sentiment_bands_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


