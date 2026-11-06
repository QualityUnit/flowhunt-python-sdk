# LinkBuildingSettingsUpdateRequest

Payload for the domain switch and policy.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**enabled** | **bool** |  | [optional] 
**policy** | [**LinkPolicySchema**](LinkPolicySchema.md) |  | [optional] 

## Example

```python
from flowhunt.models.link_building_settings_update_request import LinkBuildingSettingsUpdateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of LinkBuildingSettingsUpdateRequest from a JSON string
link_building_settings_update_request_instance = LinkBuildingSettingsUpdateRequest.from_json(json)
# print the JSON string representation of the object
print(LinkBuildingSettingsUpdateRequest.to_json())

# convert the object into a dict
link_building_settings_update_request_dict = link_building_settings_update_request_instance.to_dict()
# create an instance of LinkBuildingSettingsUpdateRequest from a dict
link_building_settings_update_request_from_dict = LinkBuildingSettingsUpdateRequest.from_dict(link_building_settings_update_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


