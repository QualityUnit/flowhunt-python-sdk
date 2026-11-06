# SiteAuditAnchorThemeSchema

Two words that keep appearing in the same anchor.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**terms** | **List[str]** |  | 
**links** | **int** |  | 

## Example

```python
from flowhunt.models.site_audit_anchor_theme_schema import SiteAuditAnchorThemeSchema

# TODO update the JSON string below
json = "{}"
# create an instance of SiteAuditAnchorThemeSchema from a JSON string
site_audit_anchor_theme_schema_instance = SiteAuditAnchorThemeSchema.from_json(json)
# print the JSON string representation of the object
print(SiteAuditAnchorThemeSchema.to_json())

# convert the object into a dict
site_audit_anchor_theme_schema_dict = site_audit_anchor_theme_schema_instance.to_dict()
# create an instance of SiteAuditAnchorThemeSchema from a dict
site_audit_anchor_theme_schema_from_dict = SiteAuditAnchorThemeSchema.from_dict(site_audit_anchor_theme_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


