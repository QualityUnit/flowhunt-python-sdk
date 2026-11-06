# AmICitedSiteTimelineSeriesResponse

One domain's impressions per day, aligned with the timeline's dates.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**site** | **str** |  | 
**is_own_domain** | **bool** |  | 
**impressions** | **List[int]** |  | [optional] 
**total** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_site_timeline_series_response import AmICitedSiteTimelineSeriesResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedSiteTimelineSeriesResponse from a JSON string
am_i_cited_site_timeline_series_response_instance = AmICitedSiteTimelineSeriesResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedSiteTimelineSeriesResponse.to_json())

# convert the object into a dict
am_i_cited_site_timeline_series_response_dict = am_i_cited_site_timeline_series_response_instance.to_dict()
# create an instance of AmICitedSiteTimelineSeriesResponse from a dict
am_i_cited_site_timeline_series_response_from_dict = AmICitedSiteTimelineSeriesResponse.from_dict(am_i_cited_site_timeline_series_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


