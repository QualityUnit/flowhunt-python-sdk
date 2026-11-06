# GSCIndexCoverageItemResponse

One page's traffic beside Google's index verdict for it.  Every verdict field is optional because a page may not have been inspected yet — the report says \"not checked\", which is not the same as \"not indexed\".

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **str** |  | 
**clicks** | **int** |  | 
**impressions** | **int** |  | 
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
from flowhunt.models.gsc_index_coverage_item_response import GSCIndexCoverageItemResponse

# TODO update the JSON string below
json = "{}"
# create an instance of GSCIndexCoverageItemResponse from a JSON string
gsc_index_coverage_item_response_instance = GSCIndexCoverageItemResponse.from_json(json)
# print the JSON string representation of the object
print(GSCIndexCoverageItemResponse.to_json())

# convert the object into a dict
gsc_index_coverage_item_response_dict = gsc_index_coverage_item_response_instance.to_dict()
# create an instance of GSCIndexCoverageItemResponse from a dict
gsc_index_coverage_item_response_from_dict = GSCIndexCoverageItemResponse.from_dict(gsc_index_coverage_item_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


