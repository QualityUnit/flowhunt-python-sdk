# UptimeOverviewResponse

Serialize fixed-window uptime and current monitor state.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**availability** | [**MetricAvailability**](MetricAvailability.md) |  | 
**window_days** | **int** |  | [optional] [default to 30]
**percentage** | **float** |  | [optional] 
**eligible_checks** | **int** |  | [optional] [default to 0]
**reachable_checks** | **int** |  | [optional] [default to 0]
**degraded_checks** | **int** |  | [optional] [default to 0]
**enabled_count** | **int** |  | [optional] [default to 0]
**down_count** | **int** |  | [optional] [default to 0]
**degraded_count** | **int** |  | [optional] [default to 0]
**paused_credits_count** | **int** |  | [optional] [default to 0]
**start** | **date** |  | [optional] 
**end** | **date** |  | [optional] 
**days** | [**List[UptimeDayOverviewResponse]**](UptimeDayOverviewResponse.md) |  | [optional] 

## Example

```python
from flowhunt.models.uptime_overview_response import UptimeOverviewResponse

# TODO update the JSON string below
json = "{}"
# create an instance of UptimeOverviewResponse from a JSON string
uptime_overview_response_instance = UptimeOverviewResponse.from_json(json)
# print the JSON string representation of the object
print(UptimeOverviewResponse.to_json())

# convert the object into a dict
uptime_overview_response_dict = uptime_overview_response_instance.to_dict()
# create an instance of UptimeOverviewResponse from a dict
uptime_overview_response_from_dict = UptimeOverviewResponse.from_dict(uptime_overview_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


