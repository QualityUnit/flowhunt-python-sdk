# AmICitedMonitoringForecastResponse

Paginated monitoring forecast with allowance and owner-wide aggregate.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**scope** | **str** |  | 
**period_start** | **datetime** |  | 
**period_end** | **datetime** |  | 
**billing_mode** | **str** |  | 
**allowance** | [**AmICitedMonitoringAllowanceResponse**](AmICitedMonitoringAllowanceResponse.md) |  | 
**summary** | [**AmICitedMonitoringSummaryResponse**](AmICitedMonitoringSummaryResponse.md) |  | 
**owner_aggregate** | [**AmICitedMonitoringSummaryResponse**](AmICitedMonitoringSummaryResponse.md) |  | 
**items** | [**List[AmICitedMonitoringItemResponse]**](AmICitedMonitoringItemResponse.md) |  | 
**total** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_monitoring_forecast_response import AmICitedMonitoringForecastResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedMonitoringForecastResponse from a JSON string
am_i_cited_monitoring_forecast_response_instance = AmICitedMonitoringForecastResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedMonitoringForecastResponse.to_json())

# convert the object into a dict
am_i_cited_monitoring_forecast_response_dict = am_i_cited_monitoring_forecast_response_instance.to_dict()
# create an instance of AmICitedMonitoringForecastResponse from a dict
am_i_cited_monitoring_forecast_response_from_dict = AmICitedMonitoringForecastResponse.from_dict(am_i_cited_monitoring_forecast_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


