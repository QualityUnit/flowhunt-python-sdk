# SiteHealthRobotsSchema

What robots.txt said, independent of which checks it fed.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**fetched** | **bool** |  | 
**http_status** | **int** |  | [optional] 
**error** | **str** |  | [optional] 
**bots** | [**List[SiteHealthBotAccessSchema]**](SiteHealthBotAccessSchema.md) |  | 
**declared_sitemaps** | **List[str]** |  | 

## Example

```python
from flowhunt.models.site_health_robots_schema import SiteHealthRobotsSchema

# TODO update the JSON string below
json = "{}"
# create an instance of SiteHealthRobotsSchema from a JSON string
site_health_robots_schema_instance = SiteHealthRobotsSchema.from_json(json)
# print the JSON string representation of the object
print(SiteHealthRobotsSchema.to_json())

# convert the object into a dict
site_health_robots_schema_dict = site_health_robots_schema_instance.to_dict()
# create an instance of SiteHealthRobotsSchema from a dict
site_health_robots_schema_from_dict = SiteHealthRobotsSchema.from_dict(site_health_robots_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


