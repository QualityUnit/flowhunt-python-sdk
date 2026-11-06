# AmICitedSentimentBrandProduct

One product line folded into a brand row (#9166), with its own scores.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | 
**normalized** | **str** |  | 
**domain** | **str** |  | [optional] 
**mentions** | **int** |  | 
**share** | **float** |  | 
**scored** | **int** |  | 
**avg** | **float** |  | [optional] 
**positive** | **int** |  | 
**neutral** | **int** |  | 
**negative** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_sentiment_brand_product import AmICitedSentimentBrandProduct

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedSentimentBrandProduct from a JSON string
am_i_cited_sentiment_brand_product_instance = AmICitedSentimentBrandProduct.from_json(json)
# print the JSON string representation of the object
print(AmICitedSentimentBrandProduct.to_json())

# convert the object into a dict
am_i_cited_sentiment_brand_product_dict = am_i_cited_sentiment_brand_product_instance.to_dict()
# create an instance of AmICitedSentimentBrandProduct from a dict
am_i_cited_sentiment_brand_product_from_dict = AmICitedSentimentBrandProduct.from_dict(am_i_cited_sentiment_brand_product_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


