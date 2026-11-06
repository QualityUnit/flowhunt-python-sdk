# BingWMTDailyMetricsResponse

Aggregated Bing search metrics for one day.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**clicks** | **int** |  | 
**impressions** | **int** |  | 
**ctr** | **float** |  | 
**average_position** | **float** |  | 
**var_date** | **date** |  | 

## Example

```python
from flowhunt.models.bing_wmt_daily_metrics_response import BingWMTDailyMetricsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of BingWMTDailyMetricsResponse from a JSON string
bing_wmt_daily_metrics_response_instance = BingWMTDailyMetricsResponse.from_json(json)
# print the JSON string representation of the object
print(BingWMTDailyMetricsResponse.to_json())

# convert the object into a dict
bing_wmt_daily_metrics_response_dict = bing_wmt_daily_metrics_response_instance.to_dict()
# create an instance of BingWMTDailyMetricsResponse from a dict
bing_wmt_daily_metrics_response_from_dict = BingWMTDailyMetricsResponse.from_dict(bing_wmt_daily_metrics_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


