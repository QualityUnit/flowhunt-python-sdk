# SiteHealthBotAccessSchema

Whether one named crawler is allowed at the site root.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | 
**allowed** | **bool** |  | 

## Example

```python
from flowhunt.models.site_health_bot_access_schema import SiteHealthBotAccessSchema

# TODO update the JSON string below
json = "{}"
# create an instance of SiteHealthBotAccessSchema from a JSON string
site_health_bot_access_schema_instance = SiteHealthBotAccessSchema.from_json(json)
# print the JSON string representation of the object
print(SiteHealthBotAccessSchema.to_json())

# convert the object into a dict
site_health_bot_access_schema_dict = site_health_bot_access_schema_instance.to_dict()
# create an instance of SiteHealthBotAccessSchema from a dict
site_health_bot_access_schema_from_dict = SiteHealthBotAccessSchema.from_dict(site_health_bot_access_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


