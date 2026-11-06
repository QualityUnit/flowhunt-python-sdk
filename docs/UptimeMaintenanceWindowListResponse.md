# UptimeMaintenanceWindowListResponse

List of maintenance windows for a workspace.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**windows** | [**List[UptimeMaintenanceWindowSchema]**](UptimeMaintenanceWindowSchema.md) |  | [optional] [default to []]

## Example

```python
from flowhunt.models.uptime_maintenance_window_list_response import UptimeMaintenanceWindowListResponse

# TODO update the JSON string below
json = "{}"
# create an instance of UptimeMaintenanceWindowListResponse from a JSON string
uptime_maintenance_window_list_response_instance = UptimeMaintenanceWindowListResponse.from_json(json)
# print the JSON string representation of the object
print(UptimeMaintenanceWindowListResponse.to_json())

# convert the object into a dict
uptime_maintenance_window_list_response_dict = uptime_maintenance_window_list_response_instance.to_dict()
# create an instance of UptimeMaintenanceWindowListResponse from a dict
uptime_maintenance_window_list_response_from_dict = UptimeMaintenanceWindowListResponse.from_dict(uptime_maintenance_window_list_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


