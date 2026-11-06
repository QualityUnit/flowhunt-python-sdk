# UptimeHeartbeatListResponse

List of every heartbeat monitor configured for a domain.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**heartbeats** | [**List[UptimeHeartbeatSchema]**](UptimeHeartbeatSchema.md) |  | [optional] [default to []]

## Example

```python
from flowhunt.models.uptime_heartbeat_list_response import UptimeHeartbeatListResponse

# TODO update the JSON string below
json = "{}"
# create an instance of UptimeHeartbeatListResponse from a JSON string
uptime_heartbeat_list_response_instance = UptimeHeartbeatListResponse.from_json(json)
# print the JSON string representation of the object
print(UptimeHeartbeatListResponse.to_json())

# convert the object into a dict
uptime_heartbeat_list_response_dict = uptime_heartbeat_list_response_instance.to_dict()
# create an instance of UptimeHeartbeatListResponse from a dict
uptime_heartbeat_list_response_from_dict = UptimeHeartbeatListResponse.from_dict(uptime_heartbeat_list_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


