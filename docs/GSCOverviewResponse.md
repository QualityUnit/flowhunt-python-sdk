# GSCOverviewResponse

Totals and daily series for current and optional comparison periods.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**current** | [**GSCMetricsResponse**](GSCMetricsResponse.md) |  | [optional] 
**freshness** | [**OrganicReportFreshnessResponse**](OrganicReportFreshnessResponse.md) |  | [optional] 
**comparison** | [**GSCMetricsResponse**](GSCMetricsResponse.md) |  | [optional] 
**changes** | [**GSCMetricChangesResponse**](GSCMetricChangesResponse.md) |  | [optional] 
**timeseries** | [**List[GSCDailyMetricsResponse]**](GSCDailyMetricsResponse.md) |  | 
**comparison_timeseries** | [**List[GSCDailyMetricsResponse]**](GSCDailyMetricsResponse.md) |  | 

## Example

```python
from flowhunt.models.gsc_overview_response import GSCOverviewResponse

# TODO update the JSON string below
json = "{}"
# create an instance of GSCOverviewResponse from a JSON string
gsc_overview_response_instance = GSCOverviewResponse.from_json(json)
# print the JSON string representation of the object
print(GSCOverviewResponse.to_json())

# convert the object into a dict
gsc_overview_response_dict = gsc_overview_response_instance.to_dict()
# create an instance of GSCOverviewResponse from a dict
gsc_overview_response_from_dict = GSCOverviewResponse.from_dict(gsc_overview_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


