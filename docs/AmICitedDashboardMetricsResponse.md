# AmICitedDashboardMetricsResponse

Response payload for the full AmICited dashboard metrics view.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workspace_id** | **str** |  | 
**domain_id** | **str** |  | 
**domain_name** | **str** |  | 
**brand_name** | **str** |  | [optional] 
**range** | [**AmICitedMetricsRange**](AmICitedMetricsRange.md) |  | 
**kpis** | [**AmICitedDashboardKpis**](AmICitedDashboardKpis.md) |  | 
**platforms** | [**List[AmICitedPlatformEntry]**](AmICitedPlatformEntry.md) |  | 
**timeseries** | [**AmICitedMetricsTimeseries**](AmICitedMetricsTimeseries.md) |  | 
**top_sources** | [**List[AmICitedTopSource]**](AmICitedTopSource.md) |  | 
**competitors** | [**List[AmICitedCompetitorEntry]**](AmICitedCompetitorEntry.md) |  | 
**cited_by_segment** | **Dict[str, List[AmICitedSegmentItem]]** |  | [optional] 
**prompts** | [**List[AmICitedPromptStat]**](AmICitedPromptStat.md) |  | 
**recent_citations** | [**List[AmICitedRecentMention]**](AmICitedRecentMention.md) |  | 
**ribbon** | **List[int]** |  | 

## Example

```python
from flowhunt.models.am_i_cited_dashboard_metrics_response import AmICitedDashboardMetricsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedDashboardMetricsResponse from a JSON string
am_i_cited_dashboard_metrics_response_instance = AmICitedDashboardMetricsResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedDashboardMetricsResponse.to_json())

# convert the object into a dict
am_i_cited_dashboard_metrics_response_dict = am_i_cited_dashboard_metrics_response_instance.to_dict()
# create an instance of AmICitedDashboardMetricsResponse from a dict
am_i_cited_dashboard_metrics_response_from_dict = AmICitedDashboardMetricsResponse.from_dict(am_i_cited_dashboard_metrics_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


