# GooglePPCDailyMetricsResponse

Paid metrics for one calendar day.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**impressions** | **int** |  | 
**clicks** | **int** |  | 
**cost_micros** | **int** |  | 
**currency_code** | **str** |  | 
**conversions** | **float** |  | 
**conversions_value** | **float** |  | [optional] [default to 0]
**average_cpc_micros** | **int** |  | 
**impression_share** | **float** |  | [optional] [default to 0]
**var_date** | **date** |  | 

## Example

```python
from flowhunt.models.google_ppc_daily_metrics_response import GooglePPCDailyMetricsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of GooglePPCDailyMetricsResponse from a JSON string
google_ppc_daily_metrics_response_instance = GooglePPCDailyMetricsResponse.from_json(json)
# print the JSON string representation of the object
print(GooglePPCDailyMetricsResponse.to_json())

# convert the object into a dict
google_ppc_daily_metrics_response_dict = google_ppc_daily_metrics_response_instance.to_dict()
# create an instance of GooglePPCDailyMetricsResponse from a dict
google_ppc_daily_metrics_response_from_dict = GooglePPCDailyMetricsResponse.from_dict(google_ppc_daily_metrics_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


