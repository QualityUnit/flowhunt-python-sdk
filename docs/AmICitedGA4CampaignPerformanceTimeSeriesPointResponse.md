# AmICitedGA4CampaignPerformanceTimeSeriesPointResponse

One reporting-currency-resolved campaign performance day.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**var_date** | **date** |  | 
**cost_micros** | **int** |  | 
**attributed_value_micros** | **int** |  | 
**attributed_conversions** | **float** |  | 
**impressions** | **int** |  | 
**clicks** | **int** |  | 
**reach** | **int** |  | 
**link_clicks** | **int** |  | 
**platform_conversions** | **float** |  | 
**cac_micros** | **float** |  | 
**cpa_micros** | **float** |  | 
**roas** | **float** |  | 
**unpriced_cost_currencies** | **List[str]** |  | 
**unpriced_value_currencies** | **List[str]** |  | 

## Example

```python
from flowhunt.models.am_i_cited_ga4_campaign_performance_time_series_point_response import AmICitedGA4CampaignPerformanceTimeSeriesPointResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedGA4CampaignPerformanceTimeSeriesPointResponse from a JSON string
am_i_cited_ga4_campaign_performance_time_series_point_response_instance = AmICitedGA4CampaignPerformanceTimeSeriesPointResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedGA4CampaignPerformanceTimeSeriesPointResponse.to_json())

# convert the object into a dict
am_i_cited_ga4_campaign_performance_time_series_point_response_dict = am_i_cited_ga4_campaign_performance_time_series_point_response_instance.to_dict()
# create an instance of AmICitedGA4CampaignPerformanceTimeSeriesPointResponse from a dict
am_i_cited_ga4_campaign_performance_time_series_point_response_from_dict = AmICitedGA4CampaignPerformanceTimeSeriesPointResponse.from_dict(am_i_cited_ga4_campaign_performance_time_series_point_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


