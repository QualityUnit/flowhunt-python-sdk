# AmICitedIndexBloatRowResponse

One URL on one engine that earns nothing, or stopped being shown.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**page** | **str** |  | 
**page_dirpath** | **str** |  | 
**platform** | **str** |  | 
**state** | **str** |  | 
**reason** | **str** |  | [optional] 
**recommendation** | **str** |  | 
**window_clicks** | **int** |  | 
**window_impressions** | **int** |  | 
**window_position** | **float** |  | [optional] 
**lifetime_clicks** | **int** |  | 
**lifetime_impressions** | **int** |  | 
**first_seen** | **date** |  | [optional] 
**last_seen** | **date** |  | [optional] 
**last_click_date** | **date** |  | [optional] 
**page_window_clicks** | **int** |  | [optional] [default to 0]
**page_lifetime_clicks** | **int** |  | [optional] [default to 0]
**index_verdict** | [**AmICitedIndexBloatVerdictResponse**](AmICitedIndexBloatVerdictResponse.md) |  | [optional] 
**sitemap** | [**AmICitedIndexBloatSitemapResponse**](AmICitedIndexBloatSitemapResponse.md) |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_index_bloat_row_response import AmICitedIndexBloatRowResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedIndexBloatRowResponse from a JSON string
am_i_cited_index_bloat_row_response_instance = AmICitedIndexBloatRowResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedIndexBloatRowResponse.to_json())

# convert the object into a dict
am_i_cited_index_bloat_row_response_dict = am_i_cited_index_bloat_row_response_instance.to_dict()
# create an instance of AmICitedIndexBloatRowResponse from a dict
am_i_cited_index_bloat_row_response_from_dict = AmICitedIndexBloatRowResponse.from_dict(am_i_cited_index_bloat_row_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


