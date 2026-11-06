# SiteHealthCheckSchema

One scored check's outcome, as the report renders it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**pillar** | **str** |  | 
**weight** | **int** |  | 
**label** | **str** |  | 
**status** | **str** |  | 
**observed** | **str** |  | [optional] 
**threshold** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.site_health_check_schema import SiteHealthCheckSchema

# TODO update the JSON string below
json = "{}"
# create an instance of SiteHealthCheckSchema from a JSON string
site_health_check_schema_instance = SiteHealthCheckSchema.from_json(json)
# print the JSON string representation of the object
print(SiteHealthCheckSchema.to_json())

# convert the object into a dict
site_health_check_schema_dict = site_health_check_schema_instance.to_dict()
# create an instance of SiteHealthCheckSchema from a dict
site_health_check_schema_from_dict = SiteHealthCheckSchema.from_dict(site_health_check_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


