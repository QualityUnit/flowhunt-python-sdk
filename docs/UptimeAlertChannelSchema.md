# UptimeAlertChannelSchema

Redacted alert channel config returned to API clients.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** |  | 
**webhook_url** | **str** |  | [optional] 
**url** | **str** |  | [optional] 
**has_secret** | **bool** |  | [optional] [default to False]

## Example

```python
from flowhunt.models.uptime_alert_channel_schema import UptimeAlertChannelSchema

# TODO update the JSON string below
json = "{}"
# create an instance of UptimeAlertChannelSchema from a JSON string
uptime_alert_channel_schema_instance = UptimeAlertChannelSchema.from_json(json)
# print the JSON string representation of the object
print(UptimeAlertChannelSchema.to_json())

# convert the object into a dict
uptime_alert_channel_schema_dict = uptime_alert_channel_schema_instance.to_dict()
# create an instance of UptimeAlertChannelSchema from a dict
uptime_alert_channel_schema_from_dict = UptimeAlertChannelSchema.from_dict(uptime_alert_channel_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


