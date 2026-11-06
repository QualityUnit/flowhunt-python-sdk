# GooglePPCOverviewResponse

Current/comparison totals and daily series.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**current** | [**List[GooglePPCMetricsResponse]**](GooglePPCMetricsResponse.md) |  | 
**comparison** | [**List[GooglePPCMetricsResponse]**](GooglePPCMetricsResponse.md) |  | 
**timeseries** | [**List[GooglePPCDailyMetricsResponse]**](GooglePPCDailyMetricsResponse.md) |  | 
**comparison_timeseries** | [**List[GooglePPCDailyMetricsResponse]**](GooglePPCDailyMetricsResponse.md) |  | 

## Example

```python
from flowhunt.models.google_ppc_overview_response import GooglePPCOverviewResponse

# TODO update the JSON string below
json = "{}"
# create an instance of GooglePPCOverviewResponse from a JSON string
google_ppc_overview_response_instance = GooglePPCOverviewResponse.from_json(json)
# print the JSON string representation of the object
print(GooglePPCOverviewResponse.to_json())

# convert the object into a dict
google_ppc_overview_response_dict = google_ppc_overview_response_instance.to_dict()
# create an instance of GooglePPCOverviewResponse from a dict
google_ppc_overview_response_from_dict = GooglePPCOverviewResponse.from_dict(google_ppc_overview_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


