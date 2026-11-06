# AmICitedTrafficSourcesResponse

Every source that sent traffic in the window, busiest first.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**sources** | [**List[AppPresentationSchemasResponsesAmicitedTrafficSourcesAmICitedTrafficSourceSeries]**](AppPresentationSchemasResponsesAmicitedTrafficSourcesAmICitedTrafficSourceSeries.md) |  | 
**countries** | [**List[AmICitedTrafficSegmentRow]**](AmICitedTrafficSegmentRow.md) | The busiest countries, organic only: the ad campaign mart carries no country, so a paid source cannot appear here. | 
**devices** | [**List[AmICitedTrafficSegmentRow]**](AmICitedTrafficSegmentRow.md) | The same, by device class. | 
**page_types** | [**List[AmICitedTrafficPageTypeRow]**](AmICitedTrafficPageTypeRow.md) | Which kind of page each source sent traffic to. Organic only and at the page grain: a label belongs to a URL, and neither the site rows nor the ad campaign rows carry one. | 
**channels** | [**List[AmICitedTrafficChannelRow]**](AmICitedTrafficChannelRow.md) | What GA4 classified the site&#39;s sessions as, which is the half the warehouse cannot see: direct, referral, social, email and AI assistants. Sessions, not clicks, and empty without a GA4 connection. | 
**paid_excluded_by_segment** | **bool** | True when a country or device narrowed the read, which drops every ad platform from &#x60;sources&#x60; because the ad mart carries neither column. | 
**prior_clicks** | **int** | Clicks over the whole comparison window, every source together, including one that sent nothing this window and so has no entry in &#x60;sources&#x60;. Null when no comparison was asked for. | [optional] 
**prior_impressions** | **int** | The same, for impressions. | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_traffic_sources_response import AmICitedTrafficSourcesResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedTrafficSourcesResponse from a JSON string
am_i_cited_traffic_sources_response_instance = AmICitedTrafficSourcesResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedTrafficSourcesResponse.to_json())

# convert the object into a dict
am_i_cited_traffic_sources_response_dict = am_i_cited_traffic_sources_response_instance.to_dict()
# create an instance of AmICitedTrafficSourcesResponse from a dict
am_i_cited_traffic_sources_response_from_dict = AmICitedTrafficSourcesResponse.from_dict(am_i_cited_traffic_sources_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


