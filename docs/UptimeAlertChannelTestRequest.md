# UptimeAlertChannelTestRequest

Payload for sending one unsaved test alert channel notification.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**channel** | [**UptimeAlertChannelRequest**](UptimeAlertChannelRequest.md) |  | 

## Example

```python
from flowhunt.models.uptime_alert_channel_test_request import UptimeAlertChannelTestRequest

# TODO update the JSON string below
json = "{}"
# create an instance of UptimeAlertChannelTestRequest from a JSON string
uptime_alert_channel_test_request_instance = UptimeAlertChannelTestRequest.from_json(json)
# print the JSON string representation of the object
print(UptimeAlertChannelTestRequest.to_json())

# convert the object into a dict
uptime_alert_channel_test_request_dict = uptime_alert_channel_test_request_instance.to_dict()
# create an instance of UptimeAlertChannelTestRequest from a dict
uptime_alert_channel_test_request_from_dict = UptimeAlertChannelTestRequest.from_dict(uptime_alert_channel_test_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


