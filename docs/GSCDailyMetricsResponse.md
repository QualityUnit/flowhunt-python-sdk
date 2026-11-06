# GSCDailyMetricsResponse

Aggregated GSC metrics for one day.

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
from flowhunt.models.gsc_daily_metrics_response import GSCDailyMetricsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of GSCDailyMetricsResponse from a JSON string
gsc_daily_metrics_response_instance = GSCDailyMetricsResponse.from_json(json)
# print the JSON string representation of the object
print(GSCDailyMetricsResponse.to_json())

# convert the object into a dict
gsc_daily_metrics_response_dict = gsc_daily_metrics_response_instance.to_dict()
# create an instance of GSCDailyMetricsResponse from a dict
gsc_daily_metrics_response_from_dict = GSCDailyMetricsResponse.from_dict(gsc_daily_metrics_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


