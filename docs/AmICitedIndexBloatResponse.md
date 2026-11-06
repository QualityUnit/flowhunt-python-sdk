# AmICitedIndexBloatResponse

One page of index-bloat rows, with the totals they were cut from.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**date_range** | [**AmICitedIndexBloatDateRangeResponse**](AmICitedIndexBloatDateRangeResponse.md) |  | 
**directory** | **str** |  | 
**platforms** | **List[str]** |  | [optional] 
**thresholds** | [**AmICitedIndexBloatThresholdsResponse**](AmICitedIndexBloatThresholdsResponse.md) |  | 
**funnel** | [**AmICitedIndexBloatFunnelResponse**](AmICitedIndexBloatFunnelResponse.md) |  | 
**directories** | [**List[AmICitedIndexBloatDirectoryResponse]**](AmICitedIndexBloatDirectoryResponse.md) |  | [optional] 
**directories_total** | **int** |  | [optional] [default to 0]
**age_bands** | [**List[AmICitedIndexBloatAgeBandResponse]**](AmICitedIndexBloatAgeBandResponse.md) |  | [optional] 
**sitemap_observed_since** | **date** |  | [optional] 
**verdict_coverage** | [**AmICitedIndexBloatCoverageResponse**](AmICitedIndexBloatCoverageResponse.md) |  | 
**warnings** | **List[str]** |  | [optional] 
**items** | [**List[AmICitedIndexBloatRowResponse]**](AmICitedIndexBloatRowResponse.md) |  | [optional] 
**total** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_index_bloat_response import AmICitedIndexBloatResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedIndexBloatResponse from a JSON string
am_i_cited_index_bloat_response_instance = AmICitedIndexBloatResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedIndexBloatResponse.to_json())

# convert the object into a dict
am_i_cited_index_bloat_response_dict = am_i_cited_index_bloat_response_instance.to_dict()
# create an instance of AmICitedIndexBloatResponse from a dict
am_i_cited_index_bloat_response_from_dict = AmICitedIndexBloatResponse.from_dict(am_i_cited_index_bloat_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


