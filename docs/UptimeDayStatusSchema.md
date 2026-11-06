# UptimeDayStatusSchema

One cell of the 90-day availability bar.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**day** | **date** |  | 
**checks** | **int** |  | 
**up_checks** | **int** |  | 
**down_checks** | **int** |  | 
**maintenance_checks** | **int** |  | 
**uptime_ratio** | **float** |  | [optional] 

## Example

```python
from flowhunt.models.uptime_day_status_schema import UptimeDayStatusSchema

# TODO update the JSON string below
json = "{}"
# create an instance of UptimeDayStatusSchema from a JSON string
uptime_day_status_schema_instance = UptimeDayStatusSchema.from_json(json)
# print the JSON string representation of the object
print(UptimeDayStatusSchema.to_json())

# convert the object into a dict
uptime_day_status_schema_dict = uptime_day_status_schema_instance.to_dict()
# create an instance of UptimeDayStatusSchema from a dict
uptime_day_status_schema_from_dict = UptimeDayStatusSchema.from_dict(uptime_day_status_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


