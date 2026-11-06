# SiteHealthFixSchema

One ranked, actionable fix in the report's top-five advice list.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**rank** | **int** |  | 
**title** | **str** |  | 
**why_it_matters** | **str** |  | 
**what_it_costs_now** | **str** |  | 
**do** | **str** |  | 
**verify** | **str** |  | 
**points** | **int** |  | 
**pillar** | **str** |  | 
**effort** | **str** |  | 
**check_ids** | **List[str]** |  | 
**page_urls** | **List[str]** |  | [optional] 

## Example

```python
from flowhunt.models.site_health_fix_schema import SiteHealthFixSchema

# TODO update the JSON string below
json = "{}"
# create an instance of SiteHealthFixSchema from a JSON string
site_health_fix_schema_instance = SiteHealthFixSchema.from_json(json)
# print the JSON string representation of the object
print(SiteHealthFixSchema.to_json())

# convert the object into a dict
site_health_fix_schema_dict = site_health_fix_schema_instance.to_dict()
# create an instance of SiteHealthFixSchema from a dict
site_health_fix_schema_from_dict = SiteHealthFixSchema.from_dict(site_health_fix_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


