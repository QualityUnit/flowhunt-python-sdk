# UptimeDailyStatusResponse

The 90-day availability bar.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**days** | [**List[UptimeDayStatusSchema]**](UptimeDayStatusSchema.md) |  | [optional] [default to []]

## Example

```python
from flowhunt.models.uptime_daily_status_response import UptimeDailyStatusResponse

# TODO update the JSON string below
json = "{}"
# create an instance of UptimeDailyStatusResponse from a JSON string
uptime_daily_status_response_instance = UptimeDailyStatusResponse.from_json(json)
# print the JSON string representation of the object
print(UptimeDailyStatusResponse.to_json())

# convert the object into a dict
uptime_daily_status_response_dict = uptime_daily_status_response_instance.to_dict()
# create an instance of UptimeDailyStatusResponse from a dict
uptime_daily_status_response_from_dict = UptimeDailyStatusResponse.from_dict(uptime_daily_status_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


