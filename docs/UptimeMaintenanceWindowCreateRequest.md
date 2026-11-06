# UptimeMaintenanceWindowCreateRequest

Payload for creating an uptime maintenance window.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain_id** | **str** |  | [optional] 
**monitor_id** | **str** |  | [optional] 
**title** | **str** |  | 
**starts_at** | **datetime** |  | 
**ends_at** | **datetime** |  | 
**recurrence** | **str** |  | [optional] [default to 'none']
**enabled** | **bool** |  | [optional] [default to True]

## Example

```python
from flowhunt.models.uptime_maintenance_window_create_request import UptimeMaintenanceWindowCreateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of UptimeMaintenanceWindowCreateRequest from a JSON string
uptime_maintenance_window_create_request_instance = UptimeMaintenanceWindowCreateRequest.from_json(json)
# print the JSON string representation of the object
print(UptimeMaintenanceWindowCreateRequest.to_json())

# convert the object into a dict
uptime_maintenance_window_create_request_dict = uptime_maintenance_window_create_request_instance.to_dict()
# create an instance of UptimeMaintenanceWindowCreateRequest from a dict
uptime_maintenance_window_create_request_from_dict = UptimeMaintenanceWindowCreateRequest.from_dict(uptime_maintenance_window_create_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


