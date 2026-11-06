# UptimeMaintenanceWindowUpdateRequest

Payload for updating an uptime maintenance window.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain_id** | **str** |  | [optional] 
**monitor_id** | **str** |  | [optional] 
**title** | **str** |  | [optional] 
**starts_at** | **datetime** |  | [optional] 
**ends_at** | **datetime** |  | [optional] 
**recurrence** | **str** |  | [optional] 
**enabled** | **bool** |  | [optional] 

## Example

```python
from flowhunt.models.uptime_maintenance_window_update_request import UptimeMaintenanceWindowUpdateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of UptimeMaintenanceWindowUpdateRequest from a JSON string
uptime_maintenance_window_update_request_instance = UptimeMaintenanceWindowUpdateRequest.from_json(json)
# print the JSON string representation of the object
print(UptimeMaintenanceWindowUpdateRequest.to_json())

# convert the object into a dict
uptime_maintenance_window_update_request_dict = uptime_maintenance_window_update_request_instance.to_dict()
# create an instance of UptimeMaintenanceWindowUpdateRequest from a dict
uptime_maintenance_window_update_request_from_dict = UptimeMaintenanceWindowUpdateRequest.from_dict(uptime_maintenance_window_update_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


