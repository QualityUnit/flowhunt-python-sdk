# NotificationSettingsManager

Someone who may change this workspace's notification settings.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**user_id** | **str** |  | 
**name** | **str** |  | 
**email** | **str** |  | 
**role** | **str** |  | 

## Example

```python
from flowhunt.models.notification_settings_manager import NotificationSettingsManager

# TODO update the JSON string below
json = "{}"
# create an instance of NotificationSettingsManager from a JSON string
notification_settings_manager_instance = NotificationSettingsManager.from_json(json)
# print the JSON string representation of the object
print(NotificationSettingsManager.to_json())

# convert the object into a dict
notification_settings_manager_dict = notification_settings_manager_instance.to_dict()
# create an instance of NotificationSettingsManager from a dict
notification_settings_manager_from_dict = NotificationSettingsManager.from_dict(notification_settings_manager_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


