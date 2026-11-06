# BingWMTOverviewResponse

Totals and daily series for current and comparison periods.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**current** | [**BingWMTMetricsResponse**](BingWMTMetricsResponse.md) |  | [optional] 
**freshness** | [**OrganicReportFreshnessResponse**](OrganicReportFreshnessResponse.md) |  | [optional] 
**comparison** | [**BingWMTMetricsResponse**](BingWMTMetricsResponse.md) |  | [optional] 
**changes** | [**BingWMTMetricChangesResponse**](BingWMTMetricChangesResponse.md) |  | [optional] 
**timeseries** | [**List[BingWMTDailyMetricsResponse]**](BingWMTDailyMetricsResponse.md) |  | 
**comparison_timeseries** | [**List[BingWMTDailyMetricsResponse]**](BingWMTDailyMetricsResponse.md) |  | 

## Example

```python
from flowhunt.models.bing_wmt_overview_response import BingWMTOverviewResponse

# TODO update the JSON string below
json = "{}"
# create an instance of BingWMTOverviewResponse from a JSON string
bing_wmt_overview_response_instance = BingWMTOverviewResponse.from_json(json)
# print the JSON string representation of the object
print(BingWMTOverviewResponse.to_json())

# convert the object into a dict
bing_wmt_overview_response_dict = bing_wmt_overview_response_instance.to_dict()
# create an instance of BingWMTOverviewResponse from a dict
bing_wmt_overview_response_from_dict = BingWMTOverviewResponse.from_dict(bing_wmt_overview_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


