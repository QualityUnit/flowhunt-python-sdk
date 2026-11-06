# AmICitedIndexBloatTimelinePointResponse

One day of the sitemap zero-impressions/zero-clicks timeline, for one engine.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**var_date** | **date** |  | 
**platform** | **str** |  | 
**total_urls** | **int** |  | 
**zero_impression_urls** | **int** |  | 
**zero_click_urls** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_index_bloat_timeline_point_response import AmICitedIndexBloatTimelinePointResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedIndexBloatTimelinePointResponse from a JSON string
am_i_cited_index_bloat_timeline_point_response_instance = AmICitedIndexBloatTimelinePointResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedIndexBloatTimelinePointResponse.to_json())

# convert the object into a dict
am_i_cited_index_bloat_timeline_point_response_dict = am_i_cited_index_bloat_timeline_point_response_instance.to_dict()
# create an instance of AmICitedIndexBloatTimelinePointResponse from a dict
am_i_cited_index_bloat_timeline_point_response_from_dict = AmICitedIndexBloatTimelinePointResponse.from_dict(am_i_cited_index_bloat_timeline_point_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


