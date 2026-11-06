# UptimeMonitorListResponse

List of every uptime monitor configured for a domain.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**monitors** | [**List[UptimeMonitorSchema]**](UptimeMonitorSchema.md) |  | [optional] [default to []]

## Example

```python
from flowhunt.models.uptime_monitor_list_response import UptimeMonitorListResponse

# TODO update the JSON string below
json = "{}"
# create an instance of UptimeMonitorListResponse from a JSON string
uptime_monitor_list_response_instance = UptimeMonitorListResponse.from_json(json)
# print the JSON string representation of the object
print(UptimeMonitorListResponse.to_json())

# convert the object into a dict
uptime_monitor_list_response_dict = uptime_monitor_list_response_instance.to_dict()
# create an instance of UptimeMonitorListResponse from a dict
uptime_monitor_list_response_from_dict = UptimeMonitorListResponse.from_dict(uptime_monitor_list_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


