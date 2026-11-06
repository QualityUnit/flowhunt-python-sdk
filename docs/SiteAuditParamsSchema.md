# SiteAuditParamsSchema

The settings a run was confirmed with.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**requests_per_second** | **float** |  | 
**concurrency** | **int** |  | 
**max_urls** | **int** |  | 
**max_duration_minutes** | **int** |  | 
**request_timeout_seconds** | **int** |  | 
**stop_error_rate** | **float** |  | 
**include_external_links** | **bool** |  | 
**include_url_patterns** | **List[str]** |  | 
**exclude_url_patterns** | **List[str]** |  | 
**repeat_every_days** | **int** |  | [optional] 
**sitemap_discovery_id** | **str** |  | [optional] 
**sitemap_urls** | **List[str]** |  | [optional] 

## Example

```python
from flowhunt.models.site_audit_params_schema import SiteAuditParamsSchema

# TODO update the JSON string below
json = "{}"
# create an instance of SiteAuditParamsSchema from a JSON string
site_audit_params_schema_instance = SiteAuditParamsSchema.from_json(json)
# print the JSON string representation of the object
print(SiteAuditParamsSchema.to_json())

# convert the object into a dict
site_audit_params_schema_dict = site_audit_params_schema_instance.to_dict()
# create an instance of SiteAuditParamsSchema from a dict
site_audit_params_schema_from_dict = SiteAuditParamsSchema.from_dict(site_audit_params_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


