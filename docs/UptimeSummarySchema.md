# UptimeSummarySchema

Uptime roll-up over a single window (e.g. 24h / 7d / 30d / 90d).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**window_days** | **int** |  | 
**total_checks** | **int** |  | 
**up_checks** | **int** |  | 
**down_checks** | **int** |  | 
**maintenance_checks** | **int** |  | 
**avg_response_time_ms** | **float** |  | [optional] 
**uptime_ratio** | **float** |  | [optional] 

## Example

```python
from flowhunt.models.uptime_summary_schema import UptimeSummarySchema

# TODO update the JSON string below
json = "{}"
# create an instance of UptimeSummarySchema from a JSON string
uptime_summary_schema_instance = UptimeSummarySchema.from_json(json)
# print the JSON string representation of the object
print(UptimeSummarySchema.to_json())

# convert the object into a dict
uptime_summary_schema_dict = uptime_summary_schema_instance.to_dict()
# create an instance of UptimeSummarySchema from a dict
uptime_summary_schema_from_dict = UptimeSummarySchema.from_dict(uptime_summary_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


