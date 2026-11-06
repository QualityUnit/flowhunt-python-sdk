# AmICitedGA4CampaignPerformanceTimeSeriesResponse

Connection, health, currency, and daily campaign observations.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**connected** | **bool** |  | 
**has_data** | **bool** |  | 
**reporting_currency_code** | **str** |  | 
**health** | [**AmICitedReportHealthResponse**](AmICitedReportHealthResponse.md) |  | 
**items** | [**List[AmICitedGA4CampaignPerformanceTimeSeriesPointResponse]**](AmICitedGA4CampaignPerformanceTimeSeriesPointResponse.md) |  | 

## Example

```python
from flowhunt.models.am_i_cited_ga4_campaign_performance_time_series_response import AmICitedGA4CampaignPerformanceTimeSeriesResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedGA4CampaignPerformanceTimeSeriesResponse from a JSON string
am_i_cited_ga4_campaign_performance_time_series_response_instance = AmICitedGA4CampaignPerformanceTimeSeriesResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedGA4CampaignPerformanceTimeSeriesResponse.to_json())

# convert the object into a dict
am_i_cited_ga4_campaign_performance_time_series_response_dict = am_i_cited_ga4_campaign_performance_time_series_response_instance.to_dict()
# create an instance of AmICitedGA4CampaignPerformanceTimeSeriesResponse from a dict
am_i_cited_ga4_campaign_performance_time_series_response_from_dict = AmICitedGA4CampaignPerformanceTimeSeriesResponse.from_dict(am_i_cited_ga4_campaign_performance_time_series_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


