# LinkBuildingSettingsResponse

One domain's link building switch, policy and counters.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**enabled** | **bool** |  | 
**policy** | [**LinkPolicySchema**](LinkPolicySchema.md) |  | 
**connected_platform** | **str** | The shop platform links are written into | [optional] 
**rule_count** | **int** |  | [optional] [default to 0]
**resources_with_links** | **int** |  | [optional] [default to 0]
**links_written** | **int** |  | [optional] [default to 0]
**apply_platforms** | **List[str]** | E-shop platforms link building can write into today | [optional] 
**connected_eshop_platforms** | **List[str]** | E-shop platforms this domain has connected, writable or not | [optional] 

## Example

```python
from flowhunt.models.link_building_settings_response import LinkBuildingSettingsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of LinkBuildingSettingsResponse from a JSON string
link_building_settings_response_instance = LinkBuildingSettingsResponse.from_json(json)
# print the JSON string representation of the object
print(LinkBuildingSettingsResponse.to_json())

# convert the object into a dict
link_building_settings_response_dict = link_building_settings_response_instance.to_dict()
# create an instance of LinkBuildingSettingsResponse from a dict
link_building_settings_response_from_dict = LinkBuildingSettingsResponse.from_dict(link_building_settings_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


