# AmICitedContentKeywordPagePairResponse

One phrase a page's own content uses, and what that page is worth.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**keyword_raw** | **str** |  | 
**keyword_norm** | **str** |  | 
**page** | **str** |  | 
**element** | **str** |  | 
**words** | **int** |  | 
**occurrences** | **int** |  | 
**inbound_internal** | **int** |  | 
**organic_clicks** | **int** |  | 
**organic_impressions** | **int** |  | 
**page_language** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_content_keyword_page_pair_response import AmICitedContentKeywordPagePairResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedContentKeywordPagePairResponse from a JSON string
am_i_cited_content_keyword_page_pair_response_instance = AmICitedContentKeywordPagePairResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedContentKeywordPagePairResponse.to_json())

# convert the object into a dict
am_i_cited_content_keyword_page_pair_response_dict = am_i_cited_content_keyword_page_pair_response_instance.to_dict()
# create an instance of AmICitedContentKeywordPagePairResponse from a dict
am_i_cited_content_keyword_page_pair_response_from_dict = AmICitedContentKeywordPagePairResponse.from_dict(am_i_cited_content_keyword_page_pair_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


