# SiteAuditTermSchema

One weighted term.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**term** | **str** |  | 
**weight** | **int** |  | 
**impressions** | **int** |  | [optional] 

## Example

```python
from flowhunt.models.site_audit_term_schema import SiteAuditTermSchema

# TODO update the JSON string below
json = "{}"
# create an instance of SiteAuditTermSchema from a JSON string
site_audit_term_schema_instance = SiteAuditTermSchema.from_json(json)
# print the JSON string representation of the object
print(SiteAuditTermSchema.to_json())

# convert the object into a dict
site_audit_term_schema_dict = site_audit_term_schema_instance.to_dict()
# create an instance of SiteAuditTermSchema from a dict
site_audit_term_schema_from_dict = SiteAuditTermSchema.from_dict(site_audit_term_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


