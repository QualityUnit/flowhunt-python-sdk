# AmICitedSentimentAnswerBrand

One brand an answer named, and how that answer treated it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**brand_name** | **str** |  | 
**domain** | **str** |  | [optional] 
**is_you** | **bool** |  | 
**position** | **int** |  | [optional] 
**sentiment** | **int** |  | [optional] 
**band** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_sentiment_answer_brand import AmICitedSentimentAnswerBrand

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedSentimentAnswerBrand from a JSON string
am_i_cited_sentiment_answer_brand_instance = AmICitedSentimentAnswerBrand.from_json(json)
# print the JSON string representation of the object
print(AmICitedSentimentAnswerBrand.to_json())

# convert the object into a dict
am_i_cited_sentiment_answer_brand_dict = am_i_cited_sentiment_answer_brand_instance.to_dict()
# create an instance of AmICitedSentimentAnswerBrand from a dict
am_i_cited_sentiment_answer_brand_from_dict = AmICitedSentimentAnswerBrand.from_dict(am_i_cited_sentiment_answer_brand_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


