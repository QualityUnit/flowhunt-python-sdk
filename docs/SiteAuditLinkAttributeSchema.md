# SiteAuditLinkAttributeSchema

How often one attribute pattern appears on internal links.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **str** |  | 
**links** | **int** |  | 
**pages** | **int** |  | 
**is_defect** | **bool** |  | 

## Example

```python
from flowhunt.models.site_audit_link_attribute_schema import SiteAuditLinkAttributeSchema

# TODO update the JSON string below
json = "{}"
# create an instance of SiteAuditLinkAttributeSchema from a JSON string
site_audit_link_attribute_schema_instance = SiteAuditLinkAttributeSchema.from_json(json)
# print the JSON string representation of the object
print(SiteAuditLinkAttributeSchema.to_json())

# convert the object into a dict
site_audit_link_attribute_schema_dict = site_audit_link_attribute_schema_instance.to_dict()
# create an instance of SiteAuditLinkAttributeSchema from a dict
site_audit_link_attribute_schema_from_dict = SiteAuditLinkAttributeSchema.from_dict(site_audit_link_attribute_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


