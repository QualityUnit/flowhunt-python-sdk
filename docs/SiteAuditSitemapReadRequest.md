# SiteAuditSitemapReadRequest

Read only discovered sitemap files, or retry their failed reads.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**sitemap_urls** | **List[str]** |  | 
**retry_failed** | **bool** |  | [optional] [default to False]

## Example

```python
from flowhunt.models.site_audit_sitemap_read_request import SiteAuditSitemapReadRequest

# TODO update the JSON string below
json = "{}"
# create an instance of SiteAuditSitemapReadRequest from a JSON string
site_audit_sitemap_read_request_instance = SiteAuditSitemapReadRequest.from_json(json)
# print the JSON string representation of the object
print(SiteAuditSitemapReadRequest.to_json())

# convert the object into a dict
site_audit_sitemap_read_request_dict = site_audit_sitemap_read_request_instance.to_dict()
# create an instance of SiteAuditSitemapReadRequest from a dict
site_audit_sitemap_read_request_from_dict = SiteAuditSitemapReadRequest.from_dict(site_audit_sitemap_read_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


