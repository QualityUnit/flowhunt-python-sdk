# UptimeHeartbeatCreateRequest

Payload for creating a heartbeat monitor.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | 
**expected_interval_seconds** | **int** |  | 
**grace_seconds** | **int** |  | [optional] [default to 300]
**alert_user_ids** | **List[str]** | Workspace-member user IDs to notify. Must be members of &#x60;&#x60;workspace_id&#x60;&#x60; — non-members return 400. Unactivated members are accepted but skipped at send time. | [optional] 

## Example

```python
from flowhunt.models.uptime_heartbeat_create_request import UptimeHeartbeatCreateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of UptimeHeartbeatCreateRequest from a JSON string
uptime_heartbeat_create_request_instance = UptimeHeartbeatCreateRequest.from_json(json)
# print the JSON string representation of the object
print(UptimeHeartbeatCreateRequest.to_json())

# convert the object into a dict
uptime_heartbeat_create_request_dict = uptime_heartbeat_create_request_instance.to_dict()
# create an instance of UptimeHeartbeatCreateRequest from a dict
uptime_heartbeat_create_request_from_dict = UptimeHeartbeatCreateRequest.from_dict(uptime_heartbeat_create_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


