# AmICitedUnifiedKeywordBrandSplitResponse

How the filtered keyword set divides between branded and non-branded.  Counted over the whole filtered set and before the brand segment narrows the page, so a reader looking at one half is still told how large the other one is.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**brand_keywords** | **int** |  | [optional] [default to 0]
**brand_clicks** | **int** |  | [optional] [default to 0]
**brand_impressions** | **int** |  | [optional] [default to 0]
**non_brand_keywords** | **int** |  | [optional] [default to 0]
**non_brand_clicks** | **int** |  | [optional] [default to 0]
**non_brand_impressions** | **int** |  | [optional] [default to 0]

## Example

```python
from flowhunt.models.am_i_cited_unified_keyword_brand_split_response import AmICitedUnifiedKeywordBrandSplitResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedUnifiedKeywordBrandSplitResponse from a JSON string
am_i_cited_unified_keyword_brand_split_response_instance = AmICitedUnifiedKeywordBrandSplitResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedUnifiedKeywordBrandSplitResponse.to_json())

# convert the object into a dict
am_i_cited_unified_keyword_brand_split_response_dict = am_i_cited_unified_keyword_brand_split_response_instance.to_dict()
# create an instance of AmICitedUnifiedKeywordBrandSplitResponse from a dict
am_i_cited_unified_keyword_brand_split_response_from_dict = AmICitedUnifiedKeywordBrandSplitResponse.from_dict(am_i_cited_unified_keyword_brand_split_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


