# UptimeHeartbeatSchema

One heartbeat monitor row shaped for the frontend list views.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**heartbeat_id** | **str** |  | 
**domain_id** | **str** |  | 
**name** | **str** |  | 
**ping_url** | **str** |  | 
**badge_url** | **str** |  | [optional] 
**expected_interval_seconds** | **int** |  | 
**grace_seconds** | **int** |  | 
**enabled** | **bool** |  | 
**alert_user_ids** | **List[str]** |  | [optional] [default to []]
**current_status** | **str** |  | 
**current_incident_id** | **str** |  | [optional] 
**last_ping_at** | **str** |  | [optional] 
**next_due_at** | **str** |  | [optional] 
**created_at** | **str** |  | 
**updated_at** | **str** |  | 

## Example

```python
from flowhunt.models.uptime_heartbeat_schema import UptimeHeartbeatSchema

# TODO update the JSON string below
json = "{}"
# create an instance of UptimeHeartbeatSchema from a JSON string
uptime_heartbeat_schema_instance = UptimeHeartbeatSchema.from_json(json)
# print the JSON string representation of the object
print(UptimeHeartbeatSchema.to_json())

# convert the object into a dict
uptime_heartbeat_schema_dict = uptime_heartbeat_schema_instance.to_dict()
# create an instance of UptimeHeartbeatSchema from a dict
uptime_heartbeat_schema_from_dict = UptimeHeartbeatSchema.from_dict(uptime_heartbeat_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


