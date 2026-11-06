# AmICitedSentimentResponse

The Sentiment report for one tracked domain.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workspace_id** | **str** |  | 
**domain_id** | **str** |  | 
**range** | [**AmICitedMetricsRange**](AmICitedMetricsRange.md) |  | 
**bands** | [**AmICitedSentimentBands**](AmICitedSentimentBands.md) |  | 
**coverage** | [**AmICitedSentimentCoverage**](AmICitedSentimentCoverage.md) |  | 
**you** | [**AmICitedSentimentBrand**](AmICitedSentimentBrand.md) |  | 
**others** | [**AmICitedSentimentOthers**](AmICitedSentimentOthers.md) |  | 
**competitors** | [**AmICitedSentimentCompetitors**](AmICitedSentimentCompetitors.md) |  | [optional] 
**brands** | [**List[AmICitedSentimentBrand]**](AmICitedSentimentBrand.md) |  | 
**per_day** | [**List[AmICitedSentimentDay]**](AmICitedSentimentDay.md) |  | 
**by_provider** | [**List[AmICitedSentimentProvider]**](AmICitedSentimentProvider.md) |  | 

## Example

```python
from flowhunt.models.am_i_cited_sentiment_response import AmICitedSentimentResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedSentimentResponse from a JSON string
am_i_cited_sentiment_response_instance = AmICitedSentimentResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedSentimentResponse.to_json())

# convert the object into a dict
am_i_cited_sentiment_response_dict = am_i_cited_sentiment_response_instance.to_dict()
# create an instance of AmICitedSentimentResponse from a dict
am_i_cited_sentiment_response_from_dict = AmICitedSentimentResponse.from_dict(am_i_cited_sentiment_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


