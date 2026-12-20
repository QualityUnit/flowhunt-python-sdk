# SiteAuditLivePageSchema

Extraction facts durable before graph analysis and final report writes.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **str** |  | 
**url_key** | **str** |  | 
**title** | **str** |  | 
**status_code** | **int** |  | 
**final_url** | **str** |  | 
**fetched_at** | **str** |  | 
**response_ms** | **int** |  | 
**word_count** | **int** |  | 
**internal_links** | **int** |  | 
**external_links** | **int** |  | 
**error** | **str** |  | 

## Example

```python
from flowhunt.models.site_audit_live_page_schema import SiteAuditLivePageSchema

# TODO update the JSON string below
json = "{}"
# create an instance of SiteAuditLivePageSchema from a JSON string
site_audit_live_page_schema_instance = SiteAuditLivePageSchema.from_json(json)
# print the JSON string representation of the object
print(SiteAuditLivePageSchema.to_json())

# convert the object into a dict
site_audit_live_page_schema_dict = site_audit_live_page_schema_instance.to_dict()
# create an instance of SiteAuditLivePageSchema from a dict
site_audit_live_page_schema_from_dict = SiteAuditLivePageSchema.from_dict(site_audit_live_page_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


