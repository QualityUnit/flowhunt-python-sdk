# PublicStatusMonitorSchema

One public monitor row.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**monitor_id** | **str** |  | 
**label** | **str** |  | 
**current_status** | **str** |  | 
**intraday_slots** | [**List[UptimeIntervalStatusSchema]**](UptimeIntervalStatusSchema.md) |  | [optional] [default to []]
**days** | [**List[UptimeDayStatusSchema]**](UptimeDayStatusSchema.md) |  | [optional] [default to []]
**uptime_percentage** | **float** |  | [optional] 

## Example

```python
from flowhunt.models.public_status_monitor_schema import PublicStatusMonitorSchema

# TODO update the JSON string below
json = "{}"
# create an instance of PublicStatusMonitorSchema from a JSON string
public_status_monitor_schema_instance = PublicStatusMonitorSchema.from_json(json)
# print the JSON string representation of the object
print(PublicStatusMonitorSchema.to_json())

# convert the object into a dict
public_status_monitor_schema_dict = public_status_monitor_schema_instance.to_dict()
# create an instance of PublicStatusMonitorSchema from a dict
public_status_monitor_schema_from_dict = PublicStatusMonitorSchema.from_dict(public_status_monitor_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


