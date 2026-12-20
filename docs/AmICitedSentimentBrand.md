# AmICitedSentimentBrand

One brand's share of voice and how favourably the answers treat it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | 
**normalized** | **str** |  | 
**domain** | **str** |  | [optional] 
**is_you** | **bool** |  | 
**is_competitor** | **bool** |  | [optional] [default to False]
**mentions** | **int** |  | 
**share** | **float** |  | 
**scored** | **int** |  | 
**avg** | **float** |  | [optional] 
**prev_avg** | **float** |  | [optional] 
**positive** | **int** |  | 
**neutral** | **int** |  | 
**negative** | **int** |  | 
**entity_type** | **str** |  | [optional] 
**products** | [**List[AmICitedSentimentBrandProduct]**](AmICitedSentimentBrandProduct.md) |  | [optional] [default to []]

## Example

```python
from flowhunt.models.am_i_cited_sentiment_brand import AmICitedSentimentBrand

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedSentimentBrand from a JSON string
am_i_cited_sentiment_brand_instance = AmICitedSentimentBrand.from_json(json)
# print the JSON string representation of the object
print(AmICitedSentimentBrand.to_json())

# convert the object into a dict
am_i_cited_sentiment_brand_dict = am_i_cited_sentiment_brand_instance.to_dict()
# create an instance of AmICitedSentimentBrand from a dict
am_i_cited_sentiment_brand_from_dict = AmICitedSentimentBrand.from_dict(am_i_cited_sentiment_brand_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


