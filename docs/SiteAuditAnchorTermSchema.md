# SiteAuditAnchorTermSchema

One word used in internal anchor text, and where it points.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**term** | **str** |  | 
**links** | **int** |  | 
**targets** | **int** |  | 

## Example

```python
from flowhunt.models.site_audit_anchor_term_schema import SiteAuditAnchorTermSchema

# TODO update the JSON string below
json = "{}"
# create an instance of SiteAuditAnchorTermSchema from a JSON string
site_audit_anchor_term_schema_instance = SiteAuditAnchorTermSchema.from_json(json)
# print the JSON string representation of the object
print(SiteAuditAnchorTermSchema.to_json())

# convert the object into a dict
site_audit_anchor_term_schema_dict = site_audit_anchor_term_schema_instance.to_dict()
# create an instance of SiteAuditAnchorTermSchema from a dict
site_audit_anchor_term_schema_from_dict = SiteAuditAnchorTermSchema.from_dict(site_audit_anchor_term_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


