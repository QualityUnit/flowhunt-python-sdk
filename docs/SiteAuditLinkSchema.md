# SiteAuditLinkSchema

One edge of a page as the graph holds it now.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**source_url** | **str** |  | 
**target_url** | **str** |  | 
**target_host** | **str** |  | 
**relation** | **str** |  | 
**source** | **str** |  | 
**is_internal** | **bool** |  | 
**placement** | **str** |  | 
**link_index** | **int** |  | [optional] 
**links_on_page** | **int** |  | [optional] 
**text_offset** | **int** |  | [optional] 
**text_length** | **int** |  | [optional] 
**in_paragraph** | **bool** |  | 
**anchor_text** | **str** |  | [optional] 
**rel** | **str** |  | [optional] 
**nofollow** | **bool** |  | 
**link_count** | **int** |  | 
**hreflang** | **str** |  | [optional] 
**first_seen** | **date** |  | 
**last_seen** | **date** |  | 
**removed_at** | **date** |  | [optional] 

## Example

```python
from flowhunt.models.site_audit_link_schema import SiteAuditLinkSchema

# TODO update the JSON string below
json = "{}"
# create an instance of SiteAuditLinkSchema from a JSON string
site_audit_link_schema_instance = SiteAuditLinkSchema.from_json(json)
# print the JSON string representation of the object
print(SiteAuditLinkSchema.to_json())

# convert the object into a dict
site_audit_link_schema_dict = site_audit_link_schema_instance.to_dict()
# create an instance of SiteAuditLinkSchema from a dict
site_audit_link_schema_from_dict = SiteAuditLinkSchema.from_dict(site_audit_link_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


