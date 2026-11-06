# SiteAuditIssuePageSchema

One page listed under an issue.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **str** |  | 
**status_code** | **int** |  | [optional] 
**title** | **str** |  | [optional] 
**issues** | **List[str]** |  | 
**pagerank_rank** | **int** |  | [optional] 
**inbound_internal** | **int** |  | 
**click_depth** | **int** |  | [optional] 
**detail** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.site_audit_issue_page_schema import SiteAuditIssuePageSchema

# TODO update the JSON string below
json = "{}"
# create an instance of SiteAuditIssuePageSchema from a JSON string
site_audit_issue_page_schema_instance = SiteAuditIssuePageSchema.from_json(json)
# print the JSON string representation of the object
print(SiteAuditIssuePageSchema.to_json())

# convert the object into a dict
site_audit_issue_page_schema_dict = site_audit_issue_page_schema_instance.to_dict()
# create an instance of SiteAuditIssuePageSchema from a dict
site_audit_issue_page_schema_from_dict = SiteAuditIssuePageSchema.from_dict(site_audit_issue_page_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


