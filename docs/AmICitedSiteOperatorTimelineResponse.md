# AmICitedSiteOperatorTimelineResponse

The daily series, and the bounds a reader needs to trust them.  One polarity at a time: `include` scoped a search to a domain and `exclude` suppressed it, so a series summing the two would plot a number that means nothing.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**polarity** | [**SiteOperatorPolarity**](SiteOperatorPolarity.md) |  | 
**dates** | **List[date]** |  | [optional] 
**series** | [**List[AmICitedSiteTimelineSeriesResponse]**](AmICitedSiteTimelineSeriesResponse.md) |  | [optional] 
**others** | [**AmICitedSiteTimelineOthersResponse**](AmICitedSiteTimelineOthersResponse.md) |  | [optional] 
**truncated** | **bool** |  | 

## Example

```python
from flowhunt.models.am_i_cited_site_operator_timeline_response import AmICitedSiteOperatorTimelineResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedSiteOperatorTimelineResponse from a JSON string
am_i_cited_site_operator_timeline_response_instance = AmICitedSiteOperatorTimelineResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedSiteOperatorTimelineResponse.to_json())

# convert the object into a dict
am_i_cited_site_operator_timeline_response_dict = am_i_cited_site_operator_timeline_response_instance.to_dict()
# create an instance of AmICitedSiteOperatorTimelineResponse from a dict
am_i_cited_site_operator_timeline_response_from_dict = AmICitedSiteOperatorTimelineResponse.from_dict(am_i_cited_site_operator_timeline_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


