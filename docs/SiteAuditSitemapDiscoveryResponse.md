# SiteAuditSitemapDiscoveryResponse

Tenant-scoped inventory and progress without crawl headers or cache data.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**discovery_id** | **str** |  | 
**status** | **str** |  | 
**source_urls** | **List[str]** |  | 
**files** | [**List[SiteAuditSitemapFileSchema]**](SiteAuditSitemapFileSchema.md) |  | 
**url_total** | **int** |  | 
**files_total** | **int** |  | 
**files_checked** | **int** |  | 
**files_failed** | **int** |  | 
**current_sitemap_url** | **str** |  | [optional] 
**created_at** | **datetime** |  | 
**updated_at** | **datetime** |  | 
**expires_at** | **datetime** |  | 
**error** | **str** |  | [optional] 
**truncated** | **bool** |  | [optional] [default to False]

## Example

```python
from flowhunt.models.site_audit_sitemap_discovery_response import SiteAuditSitemapDiscoveryResponse

# TODO update the JSON string below
json = "{}"
# create an instance of SiteAuditSitemapDiscoveryResponse from a JSON string
site_audit_sitemap_discovery_response_instance = SiteAuditSitemapDiscoveryResponse.from_json(json)
# print the JSON string representation of the object
print(SiteAuditSitemapDiscoveryResponse.to_json())

# convert the object into a dict
site_audit_sitemap_discovery_response_dict = site_audit_sitemap_discovery_response_instance.to_dict()
# create an instance of SiteAuditSitemapDiscoveryResponse from a dict
site_audit_sitemap_discovery_response_from_dict = SiteAuditSitemapDiscoveryResponse.from_dict(site_audit_sitemap_discovery_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


