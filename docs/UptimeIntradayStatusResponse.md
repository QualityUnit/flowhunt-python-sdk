# UptimeIntradayStatusResponse

The 24h availability bar (15-minute cells).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**slots** | [**List[UptimeIntervalStatusSchema]**](UptimeIntervalStatusSchema.md) |  | [optional] [default to []]

## Example

```python
from flowhunt.models.uptime_intraday_status_response import UptimeIntradayStatusResponse

# TODO update the JSON string below
json = "{}"
# create an instance of UptimeIntradayStatusResponse from a JSON string
uptime_intraday_status_response_instance = UptimeIntradayStatusResponse.from_json(json)
# print the JSON string representation of the object
print(UptimeIntradayStatusResponse.to_json())

# convert the object into a dict
uptime_intraday_status_response_dict = uptime_intraday_status_response_instance.to_dict()
# create an instance of UptimeIntradayStatusResponse from a dict
uptime_intraday_status_response_from_dict = UptimeIntradayStatusResponse.from_dict(uptime_intraday_status_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


