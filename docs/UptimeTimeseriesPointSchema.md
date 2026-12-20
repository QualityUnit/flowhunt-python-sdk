# UptimeTimeseriesPointSchema

One bucket of the availability, response-time, and page-size chart.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**bucket_start** | **str** |  | 
**checks** | **int** |  | 
**up_checks** | **int** |  | 
**maintenance_checks** | **int** |  | 
**blocked_checks** | **int** |  | [optional] [default to 0]
**avg_response_time_ms** | **float** |  | [optional] 
**avg_response_bytes** | **float** |  | [optional] 
**uptime_ratio** | **float** |  | [optional] 

## Example

```python
from flowhunt.models.uptime_timeseries_point_schema import UptimeTimeseriesPointSchema

# TODO update the JSON string below
json = "{}"
# create an instance of UptimeTimeseriesPointSchema from a JSON string
uptime_timeseries_point_schema_instance = UptimeTimeseriesPointSchema.from_json(json)
# print the JSON string representation of the object
print(UptimeTimeseriesPointSchema.to_json())

# convert the object into a dict
uptime_timeseries_point_schema_dict = uptime_timeseries_point_schema_instance.to_dict()
# create an instance of UptimeTimeseriesPointSchema from a dict
uptime_timeseries_point_schema_from_dict = UptimeTimeseriesPointSchema.from_dict(uptime_timeseries_point_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


