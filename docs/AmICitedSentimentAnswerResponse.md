# AmICitedSentimentAnswerResponse

One AI answer in full, with every brand it named and its score.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**response_id** | **str** |  | 
**prompt_id** | **str** |  | 
**prompt** | **str** |  | [optional] 
**provider** | **str** |  | 
**observed_at** | **datetime** |  | 
**response** | **str** |  | 
**brands** | [**List[AmICitedSentimentAnswerBrand]**](AmICitedSentimentAnswerBrand.md) |  | 

## Example

```python
from flowhunt.models.am_i_cited_sentiment_answer_response import AmICitedSentimentAnswerResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedSentimentAnswerResponse from a JSON string
am_i_cited_sentiment_answer_response_instance = AmICitedSentimentAnswerResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedSentimentAnswerResponse.to_json())

# convert the object into a dict
am_i_cited_sentiment_answer_response_dict = am_i_cited_sentiment_answer_response_instance.to_dict()
# create an instance of AmICitedSentimentAnswerResponse from a dict
am_i_cited_sentiment_answer_response_from_dict = AmICitedSentimentAnswerResponse.from_dict(am_i_cited_sentiment_answer_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


