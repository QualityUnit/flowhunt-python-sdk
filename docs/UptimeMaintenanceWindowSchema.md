# UptimeMaintenanceWindowSchema

One maintenance window configured for an uptime workspace.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**window_id** | **str** |  | 
**domain_id** | **str** |  | [optional] 
**monitor_id** | **str** |  | [optional] 
**title** | **str** |  | 
**starts_at** | **datetime** |  | 
**ends_at** | **datetime** |  | 
**recurrence** | **str** |  | 
**enabled** | **bool** |  | 
**created_at** | **datetime** |  | 
**updated_at** | **datetime** |  | 

## Example

```python
from flowhunt.models.uptime_maintenance_window_schema import UptimeMaintenanceWindowSchema

# TODO update the JSON string below
json = "{}"
# create an instance of UptimeMaintenanceWindowSchema from a JSON string
uptime_maintenance_window_schema_instance = UptimeMaintenanceWindowSchema.from_json(json)
# print the JSON string representation of the object
print(UptimeMaintenanceWindowSchema.to_json())

# convert the object into a dict
uptime_maintenance_window_schema_dict = uptime_maintenance_window_schema_instance.to_dict()
# create an instance of UptimeMaintenanceWindowSchema from a dict
uptime_maintenance_window_schema_from_dict = UptimeMaintenanceWindowSchema.from_dict(uptime_maintenance_window_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


