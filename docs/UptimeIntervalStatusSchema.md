# UptimeIntervalStatusSchema

One 15-minute cell of the 24h availability bar.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**bucket_start** | **str** |  | 
**checks** | **int** |  | 
**up_checks** | **int** |  | 
**degraded_checks** | **int** |  | 
**down_checks** | **int** |  | 
**maintenance_checks** | **int** |  | 
**blocked_checks** | **int** |  | [optional] [default to 0]
**uptime_ratio** | **float** |  | [optional] 

## Example

```python
from flowhunt.models.uptime_interval_status_schema import UptimeIntervalStatusSchema

# TODO update the JSON string below
json = "{}"
# create an instance of UptimeIntervalStatusSchema from a JSON string
uptime_interval_status_schema_instance = UptimeIntervalStatusSchema.from_json(json)
# print the JSON string representation of the object
print(UptimeIntervalStatusSchema.to_json())

# convert the object into a dict
uptime_interval_status_schema_dict = uptime_interval_status_schema_instance.to_dict()
# create an instance of UptimeIntervalStatusSchema from a dict
uptime_interval_status_schema_from_dict = UptimeIntervalStatusSchema.from_dict(uptime_interval_status_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


