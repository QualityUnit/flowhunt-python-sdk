# NotificationSettingsResponse

A workspace's effective notification settings.  Values are always the *effective* ones: a workspace that never saved settings gets the defaults here rather than nulls, and ``recipient_user_ids`` resolves the never-configured case to the workspace owner.  Carries no cadence — that moved to the recipient, and is served by ``GET /v2/users/me/settings``.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**unsubscribed** | **bool** |  | [optional] [default to False]
**recipient_user_ids** | **List[str]** |  | [optional] [default to []]
**managers** | [**List[NotificationSettingsManager]**](NotificationSettingsManager.md) |  | [optional] [default to []]

## Example

```python
from flowhunt.models.notification_settings_response import NotificationSettingsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of NotificationSettingsResponse from a JSON string
notification_settings_response_instance = NotificationSettingsResponse.from_json(json)
# print the JSON string representation of the object
print(NotificationSettingsResponse.to_json())

# convert the object into a dict
notification_settings_response_dict = notification_settings_response_instance.to_dict()
# create an instance of NotificationSettingsResponse from a dict
notification_settings_response_from_dict = NotificationSettingsResponse.from_dict(notification_settings_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


