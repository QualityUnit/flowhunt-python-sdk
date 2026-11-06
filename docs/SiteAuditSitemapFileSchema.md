# SiteAuditSitemapFileSchema

Public progress of one discovered sitemap file.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **str** |  | 
**status** | **str** |  | 
**url_count** | **int** |  | [optional] 
**http_status** | **int** |  | [optional] 
**error** | **str** |  | [optional] 
**selected** | **bool** |  | [optional] [default to False]

## Example

```python
from flowhunt.models.site_audit_sitemap_file_schema import SiteAuditSitemapFileSchema

# TODO update the JSON string below
json = "{}"
# create an instance of SiteAuditSitemapFileSchema from a JSON string
site_audit_sitemap_file_schema_instance = SiteAuditSitemapFileSchema.from_json(json)
# print the JSON string representation of the object
print(SiteAuditSitemapFileSchema.to_json())

# convert the object into a dict
site_audit_sitemap_file_schema_dict = site_audit_sitemap_file_schema_instance.to_dict()
# create an instance of SiteAuditSitemapFileSchema from a dict
site_audit_sitemap_file_schema_from_dict = SiteAuditSitemapFileSchema.from_dict(site_audit_sitemap_file_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


