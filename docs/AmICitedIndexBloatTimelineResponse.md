# AmICitedIndexBloatTimelineResponse

The sitemap zero-impressions timeline, one point per day per engine.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**date_range** | [**AmICitedIndexBloatDateRangeResponse**](AmICitedIndexBloatDateRangeResponse.md) |  | 
**directory** | **str** |  | 
**platforms** | **List[str]** |  | [optional] 
**points** | [**List[AmICitedIndexBloatTimelinePointResponse]**](AmICitedIndexBloatTimelinePointResponse.md) |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_index_bloat_timeline_response import AmICitedIndexBloatTimelineResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedIndexBloatTimelineResponse from a JSON string
am_i_cited_index_bloat_timeline_response_instance = AmICitedIndexBloatTimelineResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedIndexBloatTimelineResponse.to_json())

# convert the object into a dict
am_i_cited_index_bloat_timeline_response_dict = am_i_cited_index_bloat_timeline_response_instance.to_dict()
# create an instance of AmICitedIndexBloatTimelineResponse from a dict
am_i_cited_index_bloat_timeline_response_from_dict = AmICitedIndexBloatTimelineResponse.from_dict(am_i_cited_index_bloat_timeline_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


