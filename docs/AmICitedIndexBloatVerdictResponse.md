# AmICitedIndexBloatVerdictResponse

What Google's URL Inspection says about one page, when we have it.  Every field is null for a page nobody has inspected, and that is a different answer from \"not indexed\". The report renders the two differently and the response carries the counts that let it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**verdict** | **str** |  | [optional] 
**coverage_state** | **str** |  | [optional] 
**indexing_state** | **str** |  | [optional] 
**robots_txt_state** | **str** |  | [optional] 
**page_fetch_state** | **str** |  | [optional] 
**google_canonical** | **str** |  | [optional] 
**last_crawl_time** | **str** |  | [optional] 
**inspected_at** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_index_bloat_verdict_response import AmICitedIndexBloatVerdictResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedIndexBloatVerdictResponse from a JSON string
am_i_cited_index_bloat_verdict_response_instance = AmICitedIndexBloatVerdictResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedIndexBloatVerdictResponse.to_json())

# convert the object into a dict
am_i_cited_index_bloat_verdict_response_dict = am_i_cited_index_bloat_verdict_response_instance.to_dict()
# create an instance of AmICitedIndexBloatVerdictResponse from a dict
am_i_cited_index_bloat_verdict_response_from_dict = AmICitedIndexBloatVerdictResponse.from_dict(am_i_cited_index_bloat_verdict_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


