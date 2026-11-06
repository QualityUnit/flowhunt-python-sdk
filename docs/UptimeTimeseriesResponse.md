# UptimeTimeseriesResponse

The response-time / availability chart series.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**interval** | **str** |  | 
**points** | [**List[UptimeTimeseriesPointSchema]**](UptimeTimeseriesPointSchema.md) |  | [optional] [default to []]

## Example

```python
from flowhunt.models.uptime_timeseries_response import UptimeTimeseriesResponse

# TODO update the JSON string below
json = "{}"
# create an instance of UptimeTimeseriesResponse from a JSON string
uptime_timeseries_response_instance = UptimeTimeseriesResponse.from_json(json)
# print the JSON string representation of the object
print(UptimeTimeseriesResponse.to_json())

# convert the object into a dict
uptime_timeseries_response_dict = uptime_timeseries_response_instance.to_dict()
# create an instance of UptimeTimeseriesResponse from a dict
uptime_timeseries_response_from_dict = UptimeTimeseriesResponse.from_dict(uptime_timeseries_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


