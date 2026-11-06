# SiteAuditIssueCountSchema

Pages that tripped one issue code.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **str** |  | 
**severity** | **str** |  | 
**category** | **str** |  | 
**pages** | **int** |  | 

## Example

```python
from flowhunt.models.site_audit_issue_count_schema import SiteAuditIssueCountSchema

# TODO update the JSON string below
json = "{}"
# create an instance of SiteAuditIssueCountSchema from a JSON string
site_audit_issue_count_schema_instance = SiteAuditIssueCountSchema.from_json(json)
# print the JSON string representation of the object
print(SiteAuditIssueCountSchema.to_json())

# convert the object into a dict
site_audit_issue_count_schema_dict = site_audit_issue_count_schema_instance.to_dict()
# create an instance of SiteAuditIssueCountSchema from a dict
site_audit_issue_count_schema_from_dict = SiteAuditIssueCountSchema.from_dict(site_audit_issue_count_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


