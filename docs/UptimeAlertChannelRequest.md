# UptimeAlertChannelRequest

Slack or generic-webhook notification channel config.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** |  | 
**webhook_url** | **str** |  | [optional] 
**url** | **str** |  | [optional] 
**secret** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.uptime_alert_channel_request import UptimeAlertChannelRequest

# TODO update the JSON string below
json = "{}"
# create an instance of UptimeAlertChannelRequest from a JSON string
uptime_alert_channel_request_instance = UptimeAlertChannelRequest.from_json(json)
# print the JSON string representation of the object
print(UptimeAlertChannelRequest.to_json())

# convert the object into a dict
uptime_alert_channel_request_dict = uptime_alert_channel_request_instance.to_dict()
# create an instance of UptimeAlertChannelRequest from a dict
uptime_alert_channel_request_from_dict = UptimeAlertChannelRequest.from_dict(uptime_alert_channel_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


