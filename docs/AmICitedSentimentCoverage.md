# AmICitedSentimentCoverage

How many of the window's brand mentions carry a score.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**mentions** | **int** |  | 
**scored** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_sentiment_coverage import AmICitedSentimentCoverage

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedSentimentCoverage from a JSON string
am_i_cited_sentiment_coverage_instance = AmICitedSentimentCoverage.from_json(json)
# print the JSON string representation of the object
print(AmICitedSentimentCoverage.to_json())

# convert the object into a dict
am_i_cited_sentiment_coverage_dict = am_i_cited_sentiment_coverage_instance.to_dict()
# create an instance of AmICitedSentimentCoverage from a dict
am_i_cited_sentiment_coverage_from_dict = AmICitedSentimentCoverage.from_dict(am_i_cited_sentiment_coverage_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


