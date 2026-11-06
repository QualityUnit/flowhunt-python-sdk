# AmICitedKeywordPagePairsResponse

One page of (keyword, page) pairs the domain already ranks for.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**date_range** | [**AmICitedKeywordPagePairsDateRangeResponse**](AmICitedKeywordPagePairsDateRangeResponse.md) |  | 
**platforms** | **List[str]** |  | [optional] 
**items** | [**List[AmICitedKeywordPagePairResponse]**](AmICitedKeywordPagePairResponse.md) |  | [optional] 
**total** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_keyword_page_pairs_response import AmICitedKeywordPagePairsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedKeywordPagePairsResponse from a JSON string
am_i_cited_keyword_page_pairs_response_instance = AmICitedKeywordPagePairsResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedKeywordPagePairsResponse.to_json())

# convert the object into a dict
am_i_cited_keyword_page_pairs_response_dict = am_i_cited_keyword_page_pairs_response_instance.to_dict()
# create an instance of AmICitedKeywordPagePairsResponse from a dict
am_i_cited_keyword_page_pairs_response_from_dict = AmICitedKeywordPagePairsResponse.from_dict(am_i_cited_keyword_page_pairs_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


