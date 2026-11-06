# AmICitedContentKeywordPagePairsResponse

One page of phrases the domain's own pages use about themselves.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**date_range** | [**AmICitedContentKeywordPagePairsDateRangeResponse**](AmICitedContentKeywordPagePairsDateRangeResponse.md) |  | 
**run_id** | **str** |  | 
**scan_date** | **date** |  | 
**items** | [**List[AmICitedContentKeywordPagePairResponse]**](AmICitedContentKeywordPagePairResponse.md) |  | [optional] 
**total** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_content_keyword_page_pairs_response import AmICitedContentKeywordPagePairsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedContentKeywordPagePairsResponse from a JSON string
am_i_cited_content_keyword_page_pairs_response_instance = AmICitedContentKeywordPagePairsResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedContentKeywordPagePairsResponse.to_json())

# convert the object into a dict
am_i_cited_content_keyword_page_pairs_response_dict = am_i_cited_content_keyword_page_pairs_response_instance.to_dict()
# create an instance of AmICitedContentKeywordPagePairsResponse from a dict
am_i_cited_content_keyword_page_pairs_response_from_dict = AmICitedContentKeywordPagePairsResponse.from_dict(am_i_cited_content_keyword_page_pairs_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


