# UptimeHeartbeatUpdateRequest

Payload for updating a heartbeat monitor.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | [optional] 
**expected_interval_seconds** | **int** |  | [optional] 
**grace_seconds** | **int** |  | [optional] 
**enabled** | **bool** |  | [optional] 
**alert_user_ids** | **List[str]** | Workspace-member user IDs to notify. Must be members of &#x60;&#x60;workspace_id&#x60;&#x60; — non-members return 400. | [optional] 

## Example

```python
from flowhunt.models.uptime_heartbeat_update_request import UptimeHeartbeatUpdateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of UptimeHeartbeatUpdateRequest from a JSON string
uptime_heartbeat_update_request_instance = UptimeHeartbeatUpdateRequest.from_json(json)
# print the JSON string representation of the object
print(UptimeHeartbeatUpdateRequest.to_json())

# convert the object into a dict
uptime_heartbeat_update_request_dict = uptime_heartbeat_update_request_instance.to_dict()
# create an instance of UptimeHeartbeatUpdateRequest from a dict
uptime_heartbeat_update_request_from_dict = UptimeHeartbeatUpdateRequest.from_dict(uptime_heartbeat_update_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


