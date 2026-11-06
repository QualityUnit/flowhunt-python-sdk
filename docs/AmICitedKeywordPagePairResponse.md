# AmICitedKeywordPagePairResponse

One (keyword, page) pair, aggregated over the requested window.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**keyword_raw** | **str** |  | 
**keyword_norm** | **str** |  | 
**page** | **str** |  | 
**clicks** | **int** |  | 
**impressions** | **int** |  | 
**ctr** | **float** |  | 
**average_position** | **float** |  | 
**page_language** | **str** |  | [optional] 
**intent** | **str** |  | [optional] 
**intent_confidence** | **float** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_keyword_page_pair_response import AmICitedKeywordPagePairResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedKeywordPagePairResponse from a JSON string
am_i_cited_keyword_page_pair_response_instance = AmICitedKeywordPagePairResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedKeywordPagePairResponse.to_json())

# convert the object into a dict
am_i_cited_keyword_page_pair_response_dict = am_i_cited_keyword_page_pair_response_instance.to_dict()
# create an instance of AmICitedKeywordPagePairResponse from a dict
am_i_cited_keyword_page_pair_response_from_dict = AmICitedKeywordPagePairResponse.from_dict(am_i_cited_keyword_page_pair_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


