# NotificationSettingsUpdateRequest

Partial update of a workspace's notification settings.  Every field is optional — only fields present in the request body are applied, so a client can flip the unsubscribe toggle without resending the recipient list.  Carries no cadence: how often a digest arrives, and at what hour, is the recipient's own preference (``PUT /v2/users/me/settings``). A workspace decides only whether it reports and to whom.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**unsubscribed** | **bool** |  | [optional] 
**recipient_user_ids** | **List[str]** |  | [optional] 

## Example

```python
from flowhunt.models.notification_settings_update_request import NotificationSettingsUpdateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of NotificationSettingsUpdateRequest from a JSON string
notification_settings_update_request_instance = NotificationSettingsUpdateRequest.from_json(json)
# print the JSON string representation of the object
print(NotificationSettingsUpdateRequest.to_json())

# convert the object into a dict
notification_settings_update_request_dict = notification_settings_update_request_instance.to_dict()
# create an instance of NotificationSettingsUpdateRequest from a dict
notification_settings_update_request_from_dict = NotificationSettingsUpdateRequest.from_dict(notification_settings_update_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


